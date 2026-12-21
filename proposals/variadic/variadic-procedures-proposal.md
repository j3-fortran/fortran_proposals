# Proposal: Variadic Procedures and Interoperability with C Variadic Functions

```text
To:      J3 / WG5
From:    <author(s)>
Subject: User-defined variadic procedures; BIND(C) interfaces to C functions with "..."
Date:    2026-12-21
Status:  Draft for discussion
Refs:    j3-fortran/fortran_proposals#76
```

## 1. Introduction

A *variadic* procedure accepts a variable number of actual arguments. Fortran
has always had variadic intrinsics:

```text
MAX (A1, A2 [, A3, ...])        MIN (A1, A2 [, A3, ...])
```

`MAX` and `MIN` have accepted any number of arguments since the IBM 704
compiler. A user cannot write a procedure like them. Library authors simulate
one with long lists of numbered `OPTIONAL` arguments, and code generators
expand those lists.

Fortran also has **no way to call a C function declared with an ellipsis**,
such as `printf(const char *, ...)`, `open(const char *, int, ...)`, `ioctl`,
`fcntl`, `execl`, `syslog`, or `curl_easy_setopt`. The standard states
explicitly that a C prototype with `...` is not interoperable. The usual
workaround is to declare a fixed-argument interface to the variadic function.
This is undefined behaviour in C, and it gives wrong results on current
platforms, including Apple silicon and Windows x64 (Section 4.1).

This paper responds to community issue
[j3-fortran/fortran_proposals#76](https://github.com/j3-fortran/fortran_proposals/issues/76)
("Variadic functions") and proposes two related features:

- **Part A – Fortran variadic procedures.** A new `VARIADIC` attribute for a
  dummy argument, which then corresponds to zero or more actual arguments.
  Each of these is checked at compile time against the dummy's declaration.
  The procedure gets the number of arguments with `ARGUMENT_COUNT(x)` and
  refers to each one with the designator `x{i}`, without any copying.
- **Part B – BIND(C) interfaces to C variadic functions.** An interface body
  with `BIND(C)` may end its dummy argument list with `...`, which corresponds
  to the C ellipsis. The processor then makes a correct C variadic call. A
  constraint, applied at compile time, rejects actual arguments whose types C
  would silently promote.

Python's `*args` and its `ctypes` foreign-function interface were the main
inspiration. Part B's promotion rule follows Rust's `extern "C"` variadic
declarations.

## 2. Motivation

### 2.1 Numbered optional arguments

The Fortran Standard Library (stdlib, examined at commit `7aee522`) builds
error messages from a list of values of any type and rank. Because the
language has no variadic arguments, its `state_type` constructors in
`src/core/stdlib_error.fypp` declare **twenty** numbered optional arguments:

```fortran
pure type(state_type) function new_state(where_at, flag, a1,a2,a3,a4,a5,a6,a7,a8,a9,a10, &
                                         a11,a12,a13,a14,a15,a16,a17,a18,a19,a20)
    character(len=*), intent(in) :: where_at
    integer, intent(in) :: flag
    class(*), optional, intent(in), dimension(..) :: a1,a2,a3,a4,a5,a6,a7,a8,a9,a10, &
                                                     a11,a12,a13,a14,a15,a16,a17,a18,a19,a20
    call new_state%parse(where_at, flag, a1,a2,a3,a4,a5,a6,a7,a8,a9,a10, &
                         a11,a12,a13,a14,a15,a16,a17,a18,a19,a20)
end function
```

These twenty arguments are then forwarded through a further layer of
procedures, and each is processed by its own `call appendr(new_state%message,
aN)` statement. The same pattern appears in `stdlib_linalg_state` and in
`stdlib_system`'s `FS_ERROR`. A caller who passes a twenty-first value gets a
compile-time error.

The `M_msg` module linked from the issue discussion does the same for its
`str()` message builder. The issue thread contains another example, ten
`class(*), optional` arguments each tested with `PRESENT`, introduced as
"not impossible to implement, but inconvenient and limiting".

### 2.2 Why arrays are not a substitute

Passing an array, as in `f([a, b, c])`, works only in the simplest case:

| Requirement | Array argument | Variadic |
|---|---|---|
| Mixed types (`'n =', n, 'x =', x`) | No. Elements of a `CLASS(*)` array all share one dynamic type. | Yes, with `CLASS(*)`, `TYPE(*)` or `RANK(..)` |
| Character values of different lengths | No. All elements of an array constructor have the same length. | Yes (`CHARACTER(*)`) |
| Arrays of different shapes or ranks | No | Yes (assumed shape / assumed rank) |
| `INTENT(OUT)` / `INTENT(INOUT)` for each argument | No. The constructor builds a copy. | Yes |
| No copying of large data | No. The constructor copies its elements. | Yes. Arguments are passed by reference, as now. |
| Elemental over the arguments (like `MAX`) | No | Yes |

### 2.3 Typical uses

- Message, log and error builders: `call log%info('step', n, 'dt =', dt, 'res =', r)`.
- Joining strings of different lengths: `path = join('/', root, 'data', run, 'out.nc')`.
- User-defined elemental reductions such as `MAX`: `h = hypot_n(x, y, z)`.
- Operating on several arrays of different sizes at once:
  `call print_columns(u, t, x, y, z)`, `call zero_all(a, b, c)`.
- Building containers from heterogeneous values: `l = list(1, 2.5, 'three')`.
- Assertion and test helpers that report every value involved.
- Calling C APIs that are variadic (Part B).

## 3. Part A: Fortran variadic procedures

### 3.1 Overview

```fortran
pure function join(sep, parts) result(s)
    character(*), intent(in)           :: sep
    character(*), intent(in), variadic :: parts     ! zero or more actual arguments
    character(:), allocatable :: s
    integer :: i

    s = ''
    do i = 1, argument_count(parts)
        if (i > 1) s = s // sep
        s = s // parts{i}                           ! the i-th actual argument
    end do
end function

! caller
path = join('/', home, 'data', trim(run_name), 'output.nc')
```

The design rests on one rule:

> **Each actual argument associated with a variadic dummy argument `x` is
> argument-associated exactly as if it corresponded to its own, separate dummy
> argument with `x`'s declaration. `x{i}` denotes that separate dummy
> argument.**

All existing rules then apply to each argument individually, with no special
cases: type, kind and rank checking; `INTENT`; `VALUE`; `TARGET`; copy-in and
copy-out; assumed length, shape and rank; and the aliasing restrictions.

### 3.2 Declaring a variadic dummy argument

A new attribute, `VARIADIC`, may be given in a type declaration statement or
in a `VARIADIC` statement:

```fortran
real, intent(in), variadic :: x
class(*), intent(in), dimension(..), variadic :: items
character(*), intent(in), variadic :: parts
real, intent(inout), variadic :: arrays(:)
```

**Constraints (proposed):**

- A procedure shall have at most one variadic dummy argument.
- A variadic dummy argument shall be a dummy data object. Dummy procedures
  are excluded from this paper; see open question 3.
- A variadic dummy argument shall not have the `OPTIONAL` attribute, because
  zero actual arguments already expresses absence. It shall not be a coarray
  and shall not be a passed-object dummy argument.
- `ALLOCATABLE`, `POINTER`, `TARGET`, `VALUE`, `CONTIGUOUS`, `INTENT`,
  assumed-length character, assumed shape, assumed size, assumed rank,
  `CLASS(*)` and `TYPE(*)` are all permitted. Each has its usual meaning for
  every `x{i}`.
- A procedure with a variadic dummy argument requires an explicit interface
  wherever it is referenced, as for `OPTIONAL` arguments.

### 3.3 Referring to the arguments: `ARGUMENT_COUNT(x)` and `x{i}`

**`ARGUMENT_COUNT (X)`**

- **Class:** inquiry function.
- **X** shall be the name of a variadic dummy argument of the procedure in
  which the reference appears.
- **Result:** default integer scalar, the number of actual arguments
  associated with `X` (zero or more).
- `ARGUMENT_COUNT` is a specification inquiry, so it may appear in a
  specification expression. For example:

  ```fortran
  real :: work(argument_count(x))
  ```

  This mirrors `COMMAND_ARGUMENT_COUNT()`.

**Variadic argument selector `x{i}`**

- `x{i}`, where `i` is a scalar integer expression, is a designator for the
  `i`-th actual argument associated with `x`. Its value shall satisfy
  `1 <= i <= ARGUMENT_COUNT(x)`. As with array subscripts, the processor is
  not required to detect a violation.
- `x{i}` has the declared type, type parameters and attributes of `x`. Its
  dynamic type, length, shape and rank are those of its own actual argument.
  So in `character(*), variadic :: parts`, `len(parts{1})` and
  `len(parts{2})` may differ.
- `x{i}` may be followed by the usual subscripts, substrings and component
  selectors, as in `cols{j}(k)`, `parts{i}(1:1)`, `items{i}%name`. It may be
  used wherever a dummy argument of that kind may be used, including:
  - as an actual argument,
  - in variable-definition contexts (subject to `INTENT`),
  - as the selector of `ASSOCIATE`, `SELECT TYPE` and `SELECT RANK`.
- Several selectors may be in use at the same time, as in
  `if (x{i} > x{j})`. Between different `x{i}`, the aliasing rules for
  distinct dummy arguments apply.
- The name `x` without a selector may appear only:
  - as the argument of `ARGUMENT_COUNT`, or
  - as an actual argument that is forwarded to another variadic dummy
    argument (Section 3.5).

**Why braces?** `x(i)` is already an array element or a section when `x` is
an array, and `x[i]` is a coindex. Braces are, as far as the authors know,
not used by any existing Fortran syntax, so `x{i}` is unambiguous both to
compilers and to readers. Other spellings are listed in open question 1.

### 3.4 Calling a variadic procedure

- **Positional association.** Actual arguments are associated with dummy
  arguments in order. When the positional actual arguments reach the variadic
  dummy, **all remaining positional actual arguments** are associated with it.
- **Arguments after the variadic dummy are keyword-only.** Any dummy argument
  declared after the variadic dummy can be supplied only by keyword, as with
  Python's `def f(a, *args, unit=None)`.
- **No keyword for the variadic dummy.** Its actual arguments are always
  positional. Existing rules require positional arguments to precede keyword
  arguments, so every variadic actual argument comes before the first keyword
  argument.
- **Optional arguments.** `OPTIONAL` dummy arguments may appear before or
  after the variadic dummy. One before it is filled positionally, as it is
  today. Placing optional arguments *after* the variadic dummy (keyword-only)
  is recommended style.
- **Checking.** Each actual argument associated with `x` shall satisfy the
  requirements that would apply if it corresponded to a non-variadic dummy
  argument declared like `x`. These are checked at compile time in the usual
  way.

```fortran
subroutine log_msg(level, parts, unit, advance)
    integer, intent(in) :: level
    class(*), intent(in), dimension(..), variadic :: parts
    integer, intent(in), optional :: unit               ! keyword-only
    logical, intent(in), optional :: advance            ! keyword-only
    ...
end subroutine

call log_msg(INFO, 'iteration', it, 'residual', res)            ! valid
call log_msg(INFO, 'done', unit=u)                              ! valid
call log_msg(INFO)                                              ! valid: zero variadic arguments
call log_msg(level=INFO, 'x')                                   ! invalid: positional after keyword (existing rule)
```

This settles the keyword questions raised in the issue thread without any new
argument-matching rules: the only new rule is that the variadic dummy
consumes the remaining positional actual arguments.

### 3.5 Forwarding

Wrappers must be able to pass their argument list on. A variadic dummy name
written without a selector, as an actual argument corresponding to another
procedure's variadic dummy, **forwards** its whole argument list:

```fortran
subroutine log_error(parts)
    class(*), intent(in), dimension(..), variadic :: parts
    call log_msg(ERROR, 'ERROR:', parts, unit=error_unit)   ! 'ERROR:', then every argument in parts
end subroutine
```

- The forwarded arguments are spliced into the list in place, so other
  positional actual arguments may come before or after them.
- Each forwarded `parts{i}` must be acceptable to the callee's variadic dummy.
  This is checked against the *declaration* of `parts`. Forwarding
  `CLASS(*), DIMENSION(..)` arguments to a dummy declared `REAL` is therefore
  rejected at compile time.

### 3.6 Heterogeneous arguments

A variadic dummy of type `CLASS(*)` or `TYPE(*)`, or of rank `RANK(..)`,
accepts arguments of different types or ranks. These are handled with the
existing constructs:

```fortran
do i = 1, argument_count(items)
    select type (it => items{i})
    type is (integer);      write(unit, '(i0,1x)', advance='no') it
    type is (real);         write(unit, '(g0,1x)', advance='no') it
    type is (character(*)); write(unit, '(a,1x)',  advance='no') it
    class default;          write(unit, '(a,1x)',  advance='no') '<?>'
    end select
end do
```

Type safety is therefore the programmer's choice. A variadic dummy declared
`REAL` accepts only default real arguments, checked at compile time. Run-time
type dispatch happens only when the dummy is explicitly declared polymorphic,
as for non-variadic dummy arguments today.

### 3.7 Elemental variadic procedures

In an elemental procedure, a variadic dummy argument is scalar, and its actual
arguments may be arrays. As for any elemental reference, every array actual
argument, variadic or not, shall be conformable. This lets users write their
own `MAX`:

```fortran
elemental function hypot_n(x) result(h)
    real, intent(in), variadic :: x
    real :: h
    integer :: i
    h = 0.0
    do i = 1, argument_count(x)
        h = h + x{i}**2
    end do
    h = sqrt(h)
end function

d = hypot_n(dx, dy, dz)      ! dx, dy, dz: conformable arrays, or scalars
```

### 3.8 Interfaces, procedure pointers, type-bound procedures, generics

- **Interfaces.** `VARIADIC` is a characteristic of the dummy argument. It
  therefore appears in interface bodies and abstract interfaces, and it takes
  part in procedure-pointer and dummy-procedure interface matching.
- **Type-bound procedures.** These may have a variadic dummy argument, which
  is never the passed-object argument.
- **Generic resolution (proposed rule).** Two specific procedures, at least
  one of which has a variadic dummy argument, are distinguishable if they are
  distinguishable under the existing rules for every *expansion*, in which the
  variadic dummy is replaced by *k* non-optional dummy arguments with its
  declaration, for each *k* ≥ 0.

  Only finitely many *k* need checking: up to one more than the largest
  number of dummy arguments in the other specific. The rule can therefore be
  enforced at compile time, and it lets a variadic `REAL` specific coexist
  with a variadic `CHARACTER(*)` specific, or with a non-variadic specific
  whose first argument has a different type.

### 3.9 Implementation model and performance

The issue thread asks whether variadic arguments imply building a temporary
array. They do not. A straightforward implementation works like this:

- **At the call site,** the caller passes two hidden arguments in the
  variadic dummy's position: the count *n*, and the address of an *argument
  vector* of *n* entries. Each entry is exactly what the processor would pass
  for one non-variadic dummy with `x`'s declaration: an address, a
  descriptor, and/or a hidden character length.
- **No argument data is copied,** except where copy-in/copy-out would happen
  anyway, for example when a non-contiguous actual argument meets a
  `CONTIGUOUS` dummy.
- **`x{i}`** is an indexed load from the vector, followed by the same access
  code used for an ordinary dummy argument.
- **Forwarding** the whole list passes the same vector. Splicing in extra
  arguments builds a new vector of *n + m* references, still without copying
  any data.
- **Elemental references** are handled with the same mechanism, applied
  element by element. Compilers already generate inline code for `MAX` and
  `MIN` with many arguments.

Every major compiler already passes descriptors for assumed-shape and
assumed-rank arguments, and null indicators for absent optional arguments.
The argument vector is a small extension of that machinery.

## 4. Part B: Interoperability with C variadic functions

### 4.1 The problem today

The interoperability rules say that a Fortran interface is interoperable with
a C prototype only if the prototype **does not have variable arguments as
denoted by the ellipsis (`...`)**. A note also states that no mechanism is
provided for interoperating with such C functions.

Programmers work around this in one of two ways.

**Workaround 1: a C shim for every call signature.**

```c
int printf_int(const char *fmt, int x)            { return printf(fmt, x); }
int printf_dbl(const char *fmt, double x)         { return printf(fmt, x); }
int curl_setopt_ptr(CURL *h, CURLoption o, void *p) { return curl_easy_setopt(h, o, p); }
```

This needs a C compiler and mixed-language builds, and it multiplies the code
with every argument combination.

**Workaround 2: declare the variadic function as if it had fixed arguments.**

```fortran
interface
    function printf_dbl(fmt, x) bind(c, name='printf')   ! WRONG: printf is variadic
        import :: c_char, c_double, c_int
        character(kind=c_char), intent(in) :: fmt(*)
        real(c_double), value :: x
        integer(c_int) :: printf_dbl
    end function
end interface
```

In C, calling a variadic function through a non-variadic function type is
**undefined behaviour** (C17 §6.5.2.2). It also fails in practice, because
major ABIs pass variadic arguments differently from fixed ones:

| Platform ABI | How a variadic call differs | Effect of the "fixed-argument" workaround |
|---|---|---|
| **Apple arm64** (macOS, iOS on Apple silicon) | **All variadic arguments are passed on the stack**; fixed arguments go in registers | Every variadic argument is read from the wrong place, so output is garbage |
| **Windows x64** | Floating-point variadic arguments must also be copied into the matching integer register | `double` arguments are read as garbage |
| **x86-64 System V** (Linux, BSD, Intel macOS) | The caller sets `%al` to the number of vector registers used | Floating-point arguments may be lost, depending on leftover register contents |
| AArch64 AAPCS64 (Linux), 32-bit x86 | Same as fixed arguments for most types | Often appears to work, which is why the bug survives |

C also applies the **default argument promotions** to variadic arguments:
`float` → `double`, and `char`, `short` and `_Bool` → `int`. A Fortran
`real(c_float), value` argument passed through the workaround interface
therefore delivers a `float` where the callee reads a `double`.

These are not obscure APIs. Some widely used C functions that are variadic:

- **POSIX:** `open` (its `mode` argument), `fcntl`, `ioctl`, `execl`,
  `execlp`, `syslog`.
- **Formatted output:** the `printf` family.
- **Libraries:**
  - libcurl `curl_easy_setopt` / `curl_easy_getinfo`;
  - SQLite `sqlite3_config`;
  - the CPython C API `Py_BuildValue` / `PyArg_ParseTuple`;
  - GLib `g_object_set`;
  - many logging and error-reporting functions in numerical libraries.

### 4.2 Proposed syntax: `...` in a BIND(C) interface

```fortran
interface
    function printf(format, ...) bind(c, name='printf') result(n)
        import :: c_char, c_int
        character(kind=c_char), intent(in) :: format(*)
        integer(c_int) :: n
    end function
end interface
```

- `...` may appear only as the **last** item of the dummy argument list of an
  **interface body** (including abstract interfaces) that has a
  `language-binding-spec` (`BIND(C)`).
- It may not appear in a subprogram with a body. Defining a C-variadic
  procedure *in* Fortran is out of scope; see Section 4.6.
- It may be the only item, matching C23's `void f(...)`.
- An interface with `...` is interoperable with a C prototype that has the
  same fixed parameters followed by an ellipsis. It may be used for procedure
  pointers, and with `C_F_PROCPOINTER`, so that variadic functions obtained
  through `dlsym` and similar mechanisms can be called.

`...` is not a valid token anywhere in Fortran today, so it cannot be confused
with existing syntax. It also reads the same way as the C prototype it
mirrors. It is spelled differently from the Part A `VARIADIC` attribute on
purpose. A C ellipsis has no Fortran declaration: its arguments are passed by
value, follow C rules, and cannot be accessed from Fortran. Reusing
`VARIADIC` would suggest otherwise.

### 4.3 Requirements on the actual arguments

Actual arguments after those associated with named dummy arguments are *C
variadic arguments*. They are positional only, so when any are present, all
the named dummy arguments must be supplied positionally.

Each C variadic argument shall be a **scalar**, and shall be one of the
following:

| Fortran actual argument | Passed as | Notes |
|---|---|---|
| `INTEGER` of interoperable kind with `BIT_SIZE` ≥ `BIT_SIZE(0_c_int)` | the corresponding C integer type, by value | e.g. `c_int`, `c_long`, `c_long_long`, `c_size_t`, `c_int64_t` |
| `REAL(c_double)`, `REAL(c_long_double)` | `double`, `long double`, by value | |
| `COMPLEX(c_double_complex)`, `COMPLEX(c_long_double_complex)` | `double _Complex`, `long double _Complex`, by value | |
| `TYPE(C_PTR)`, `TYPE(C_FUNPTR)` | `void *`, function pointer, by value | Use `C_LOC` / `C_FUNLOC` to pass addresses |
| Interoperable derived type (`BIND(C)`) | the corresponding `struct`, by value | |
| `CHARACTER(KIND=c_char)` of any length | `char *` pointing to its first character | Convenience rule, see below |

**Constraint (promotion safety).** An actual argument of a type and kind that
C would change through the default argument promotions is **rejected at
compile time**. This covers:

- `REAL(c_float)`, unless `c_float == c_double`;
- integers narrower than `int`;
- `LOGICAL(c_bool)`.

The programmer converts such values explicitly, e.g. `real(x, c_double)` or
`merge(1_c_int, 0_c_int, flag)`. Silent promotion is what C does; Rust takes
the explicit approach (`extern "C"` variadic calls reject `f32`, `i8`, `i16`
and `bool`). Being explicit means the call never quietly differs from what
the reader sees. A common example it catches: a default-real literal such as
`1.5`, which is usually `c_float`, passed to `printf("%f")`.

**Character convenience rule.** A `CHARACTER(KIND=c_char)` scalar is passed as
a pointer to its first character. If the actual argument is an expression, it
is evaluated into a temporary that lives until the call returns. Without this
rule, every `%s` argument would need a named `TARGET` variable and `C_LOC`.
The processor does **not** append a null terminator: `'text'//c_null_char`
(or Fortran 2023's `F_C_STRING`) is the programmer's job, just as in C. To
pass a single `char` value, which C promotes to `int`, pass
`int(ichar(c), c_int)`. Python's `ctypes` behaves the same way: `bytes`
objects are passed as `char *` automatically, but a Python `float` must be
wrapped explicitly in `c_double`.

**Not permitted:**

- arrays (pass `C_LOC(a)`);
- polymorphic, assumed-type and assumed-rank objects;
- non-interoperable kinds;
- `LOGICAL` (convert to an integer).

The processor cannot check that the arguments match what the C function
expects (a format string, a sentinel, an option code). As in C, that is the
programmer's responsibility.

### 4.4 Semantics

A reference to a procedure whose interface has `...` is a C variadic call.
The processor passes the named arguments according to their interoperable
declarations, and the C variadic arguments by value as described in
Section 4.3. The callee sees exactly what it would see if a C caller had
passed expressions of the corresponding C types. The processor uses the
platform's variadic calling convention, which its C companion processor
already implements.

### 4.5 Forwarding Fortran variadic arguments to C

A Part A variadic dummy may be forwarded (Section 3.5) to a `...` interface,
**if its declaration satisfies Section 4.3 for every argument.** This means a
scalar of a permitted interoperable type, not `CLASS(*)` or `TYPE(*)`. For
example:

```fortran
subroutine log_values(fmt, values)
    character(kind=c_char, len=*), intent(in) :: fmt
    real(c_double), intent(in), variadic :: values
    integer(c_int) :: n
    n = printf(fmt, values)        ! each values{i} passed as a double
end subroutine
```

Forwarding heterogeneous (`CLASS(*)`) arguments to C would require building a
variadic call at run time (what libffi does). That is out of scope.

### 4.6 Out of scope for Part B

- **Defining** a C-variadic procedure in Fortran, i.e. a `BIND(C)` procedure
  body with `...`. This would need a `C_VA_LIST` type and `va_start` /
  `va_arg` / `va_end` equivalents. It is a natural follow-up once callers
  exist.
- **Calling `va_list` functions** (`vprintf`, `vsnprintf`): Fortran cannot
  construct a `va_list`. This is related to the previous item.
- **Calls whose argument list is built at run time** (libffi-style).

## 5. Answers to the questions raised in issue #76

| Question from the discussion | Answer in this proposal |
|---|---|
| How is type safety ensured? Must all arguments have the same type and rank? | Each argument is checked at compile time against the variadic dummy's declaration. The arguments are homogeneous unless the programmer opts in with `CLASS(*)`, `TYPE(*)` or `RANK(..)`, and then uses `SELECT TYPE` / `SELECT RANK` (§3.6). |
| How do variadic arguments interact with keyword arguments, e.g. `call f(posarg2=2, posarg1=1, 3, 4, 5)`? | Variadic actual arguments are positional only; dummies after the variadic one are keyword-only. That example is already invalid today, since positional arguments may not follow keyword ones. No new matching rules are needed (§3.4). |
| Should `OPTIONAL` and variadic arguments be mutually exclusive? | No need. The positional rule handles optionals before the variadic dummy, and optionals after it are keyword-only, as in Python (§3.4). |
| Doesn't this imply building a temporary array? | No. A vector of references (addresses or descriptors) is passed, and no data is copied (§3.9). |
| Why not just use arrays, or `NORM2`? | Arrays cannot mix types, character lengths, shapes or ranks; they copy their data; and they cannot provide `INTENT(OUT)` for each argument (§2.2). |
| The `GET_VARIADIC_ARGUMENT` design sketched in the thread? | Considered in §7. The designator `x{i}` gives the same flexibility without re-associating a named dummy part-way through execution, and it allows `x{i}` and `x{j}` to be used together. |
| `MAX`-style keywords `A1=, A2=, A3=`? | Not proposed. See open question 2. |

## 6. Examples

### 6.1 stdlib's `state_type` constructor, rewritten

```fortran
pure type(state_type) function new_state(where_at, flag, args)
    character(len=*), intent(in) :: where_at
    integer, intent(in) :: flag
    class(*), intent(in), dimension(..), variadic :: args
    integer :: i

    new_state%state   = flag
    new_state%message = ''
    do i = 1, argument_count(args)
        call appendr(new_state%message, args{i})     ! args{i} is class(*), dimension(..)
    end do
    if (len_trim(where_at) > 0) new_state%where_at = adjustl(where_at)
end function

err = state_type('solve', LINALG_VALUE_ERROR, 'matrix of shape', shape(a), 'is not square')
```

This one procedure replaces twenty optional arguments and twenty `appendr`
calls, removes the twenty-argument limit, and drops a forwarding layer.

### 6.2 Several arrays of different lengths (from the issue thread)

```fortran
subroutine print_columns(unit, cols)
    integer, intent(in) :: unit
    real, intent(in), variadic :: cols(:)
    integer :: i, j, n

    n = argument_count(cols)
    if (n == 0) return
    do i = 1, minval([(size(cols{j}), j = 1, n)])
        write(unit, '(*(es14.6,1x))') (cols{j}(i), j = 1, n)
    end do
end subroutine

call print_columns(u, t, x, y, z)
```

### 6.3 `INTENT(OUT)` for each argument

```fortran
subroutine zero_all(arrays)
    real, intent(out), variadic :: arrays(..)
    integer :: i
    do i = 1, argument_count(arrays)
        select rank (a => arrays{i})
        rank (1); a = 0.0
        rank (2); a = 0.0
        rank (3); a = 0.0
        end select
    end do
end subroutine

call zero_all(vec, mat, field3d)
```

### 6.4 Calling `printf` and `open`

```fortran
use, intrinsic :: iso_c_binding
interface
    function printf(format, ...) bind(c, name='printf') result(n)
        import :: c_char, c_int
        character(kind=c_char), intent(in) :: format(*)
        integer(c_int) :: n
    end function
    function c_open(path, flags, ...) bind(c, name='open') result(fd)
        import :: c_char, c_int
        character(kind=c_char), intent(in) :: path(*)
        integer(c_int), value :: flags
        integer(c_int) :: fd
    end function
end interface
integer(c_int) :: n, fd

n = printf('%s: %d iterations, residual %.3e' // c_new_line // c_null_char, &
           'solver' // c_null_char, 42_c_int, 1.25e-9_c_double)

! O_WRONLY, O_CREAT: values from the platform's <fcntl.h>
fd = c_open('out.dat' // c_null_char, ior(O_WRONLY, O_CREAT), int(o'644', c_int))

n = printf('%f' // c_null_char, 1.5)      ! compile-time error: default real is c_float; use 1.5_c_double
```

### 6.5 libcurl without C shims

```fortran
interface
    function curl_easy_setopt(handle, option, ...) bind(c, name='curl_easy_setopt') result(rc)
        import :: c_ptr, c_int
        type(c_ptr), value    :: handle
        integer(c_int), value :: option
        integer(c_int) :: rc
    end function
end interface

rc = curl_easy_setopt(curl, CURLOPT_URL, 'https://example.org/data.json' // c_null_char)
rc = curl_easy_setopt(curl, CURLOPT_TIMEOUT, 30_c_long)
rc = curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, c_funloc(write_callback))
rc = curl_easy_setopt(curl, CURLOPT_WRITEDATA, c_loc(buffer))
```

## 7. Comparison with other languages and alternatives considered

### 7.1 Other languages

| Language | User-defined variadics | Model | Calls C `...` |
|---|---|---|---|
| C | `f(int n, ...)` + `<stdarg.h>` | Untyped; the callee must know the types | — |
| C++ | Variadic templates, `std::initializer_list` | Compile-time parameter packs | Yes (C ellipsis) |
| Python | `def f(*args, **kwargs)` | Tuple of objects | Yes (`ctypes`; floats must be wrapped explicitly) |
| Java / C# / Kotlin | `T... xs` / `params T[] xs` / `vararg` | Homogeneous, materialized as an array | Via JNI / P/Invoke shims |
| Go / Swift | `xs ...T` / `T...` | Homogeneous slice/array; `...any` for mixed | cgo cannot call C variadics directly (Go) |
| Julia | `f(args...)` | Tuple; specialized at compile time | Yes (`@ccall` with `;` varargs) |
| Rust | Macros only (`println!`) | Expansion at compile time | **Yes**: `extern "C" { fn printf(f: *const c_char, ...) -> c_int; }`, rejecting unpromoted `f32`/`i8`/`i16`/`bool` |
| **Fortran (proposed)** | `VARIADIC` dummy, `x{i}`, `ARGUMENT_COUNT` | Each argument associated by reference, as a separate dummy; homogeneous unless polymorphic | `...` in a `BIND(C)` interface; promotion-unsafe types rejected |

### 7.2 Alternatives considered

1. **Numbered optional arguments (status quo).** Imposes a fixed limit, with
   boilerplate that grows linearly, and is often generated by preprocessors
   such as fypp (§2.1).
2. **Arrays and array constructors.** Homogeneous, copying, and unable to
   provide `INTENT(OUT)` (§2.2).
3. **A generic interface with *N* specifics.** The number of specifics grows
   combinatorially with types × counts, and there is still a limit.
4. **Re-associating a named dummy with each argument in turn** (a
   `GET_VARIADIC_ARGUMENT(i, x)` subroutine, sketched in the issue
   discussion).
   - This makes association a mutable state that changes part-way through the
     procedure, which complicates both reasoning and optimization.
   - Two arguments cannot be accessed at once, so comparing `x{i}` with
     `x{j}` would not be possible.
   - The interface of such an intrinsic cannot be written in Fortran, because
     its argument would need every possible type and rank.

   The designator approach has none of these problems.
5. **Parameter packs as part of the Fortran 202Y generic programming
   (templates) work.** These are complementary. Packs that are expanded at
   compile time suit type-level metaprogramming. This proposal covers the
   common run-time case without requiring templates, and the two could be
   combined later.
6. **Part B: silent default argument promotion, as in C.** Rejected in favour
   of the constraint in §4.3. Promotion would make
   `printf('%f', 1.5)` work, but it would also hide `c_float`/`c_double`
   mismatches in other APIs, for example in callbacks registered through
   variadic setters. See open question 6.
7. **Part B: spell the ellipsis as a dummy argument,
   `TYPE(*), VALUE, VARIADIC :: args`.** Rejected because these arguments have
   no Fortran-side declaration or access, and because `TYPE(*)` with `VALUE`
   is currently prohibited. See open question 8.

## 8. Open questions for the committee

1. **Spelling of the selector.** Is `x{i}` acceptable? Alternatives:
   - a designator-valued intrinsic, `VARIADIC_ARGUMENT(x, i)`, modelled on
     pointer-function references in variable-definition contexts;
   - `x(i:)`-style forms (ambiguous for array dummies);
   - a dedicated iteration construct.
2. **Keyword access.** Should `MAX`-style numbered keywords (`x1=`, `x2=`, …)
   be allowed, for consistency with the description of intrinsic procedures?
3. **Variadic dummy procedures**, such as
   `procedure(f), variadic :: callbacks`.
4. **More than one variadic dummy per procedure.** The second would have to
   be keyword-only. The authors suggest not allowing it.
5. **Spreading an array into variadic arguments** at the call site (Python's
   `f(*xs)`).
6. **Part B promotion.** Should the processor reject promotion-unsafe
   arguments (as proposed), or promote them silently (as C does)?
7. **Part B character convenience rule.** Keep it? Should it also cover
   contiguous arrays (passed as a pointer to their first element)?
8. **Part B syntax.** Is `...` acceptable, or is a named dummy with an
   attribute preferred?
9. **Part B callee side.** Should `C_VA_LIST` and the ability to *define*
   C-variadic procedures in Fortran be part of the same revision?

## 9. Implementation feasibility

- **Part A** needs no new code-generation concepts. The argument vector
  (§3.9) is built from the same components compilers already pass for
  optional, assumed-length, assumed-shape and assumed-rank arguments. The
  front end already performs per-argument checking for `MAX` and `MIN`.
- **Part B** relies on support for variadic calls that every Fortran
  compiler's back end already has, since all of them also compile C or share
  a C toolchain:
  - GCC's middle end (gfortran) and LLVM (flang, Intel ifx, AMD and NVIDIA
    LLVM-based compilers) both represent variadic calls directly, and already
    implement the ABI differences listed in §4.1.
  - The front-end work is parsing `...`, checking the constraint in §4.3, and
    marking the call as variadic.

## 10. References

1. j3-fortran/fortran_proposals issue #76, *Variadic functions*:
   <https://github.com/j3-fortran/fortran_proposals/issues/76>
2. Python: `*args` (*Arbitrary Argument Lists*,
   <https://docs.python.org/3/tutorial/controlflow.html#arbitrary-argument-lists>);
   `ctypes` (<https://docs.python.org/3/library/ctypes.html>).
3. Fortran stdlib: `src/core/stdlib_error.fypp` (`state_type` constructors,
   arguments `a1`…`a20`), `src/linalg_core/stdlib_linalg_state.fypp`, and
   `src/system/stdlib_system.F90` (`FS_ERROR`), at commit `7aee522`:
   <https://github.com/fortran-lang/stdlib>
4. `M_msg` (example linked in the issue discussion):
   <https://github.com/urbanjost/M_msg>
5. ISO/IEC 9899:2018 (C17): §6.5.2.2 *Function calls* (default argument
   promotions; calls through incompatible function types); §7.16
   `<stdarg.h>`. ISO/IEC 9899:2024 (C23): `...` without named parameters.
6. Apple, *Writing ARM64 code for Apple platforms*: variadic arguments are
   passed on the stack. Microsoft, *x64 calling convention*: varargs.
   *System V AMD64 ABI*: `%al` for variadic calls.
7. Rust reference: `extern` blocks with variadic parameters.
8. Companion papers in this repository: `file-system-proposal.md`,
   `execute-command-line-proposal.md`.
