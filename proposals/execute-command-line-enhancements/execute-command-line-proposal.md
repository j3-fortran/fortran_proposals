# Proposal: Asynchronous Command Control for `EXECUTE_COMMAND_LINE`

```text
To:      J3 / WG5
From:    Jacob Williams
Subject: Waiting for, polling and terminating asynchronous commands
Date:    2026-12-20
Status:  Draft for discussion
Refs:    j3-fortran/fortran_proposals#99
```

## 1. Introduction

Fortran 2008 added `EXECUTE_COMMAND_LINE`, which can run a command
asynchronously:

```fortran
call execute_command_line('my_long_process.exe', wait=.false.)
```

Once the command has started, the program has no further connection to it. It
cannot:

- find out whether the command is still running,
- wait for it to finish, with or without a time limit,
- obtain its exit status (`EXITSTAT` is left unchanged for asynchronous
  execution), or
- stop it.

The asynchronous form is therefore rarely useful in practice. A program must
"start a process and hope for the best", or else build its own signalling out
of sentinel files and polling.

This paper responds to community issue
[j3-fortran/fortran_proposals#99](https://github.com/j3-fortran/fortran_proposals/issues/99)
("Extension to `EXECUTE_COMMAND_LINE`"). It proposes three things:

1. an optional `ID` argument to `EXECUTE_COMMAND_LINE` that identifies an
   asynchronous command;
2. a new intrinsic subroutine, `WAIT_FOR_COMMAND`, that polls for completion,
   or waits with an optional timeout, and returns the exit status;
3. a new intrinsic subroutine, `TERMINATE_COMMAND`, that asks a command to
   stop, or forces it to stop.

A second tier, inspired by Python's `subprocess.run`, adds the synchronous
conveniences that users ask for most often: capturing standard output and
standard error, supplying standard input, and a timeout.

The design is modelled on Python's
[`subprocess`](https://docs.python.org/3/library/subprocess.html) module
(`Popen.poll`, `Popen.wait`, `Popen.terminate`, `Popen.kill`). Its identifier
model follows Fortran's own asynchronous I/O (`ID=` and the `WAIT`
statement). It has been compared against the experimental process API in the
Fortran Standard Library (`stdlib_system`); see [Section 5](#5-overlap-with-fortran-stdlib).

## 2. The status quo

### 2.1 What the standard says today

```text
EXECUTE_COMMAND_LINE (COMMAND [, WAIT, EXITSTAT, CMDSTAT, CMDMSG])
```

- **`WAIT`**: if present with the value false, and the processor supports
  asynchronous execution, the command runs asynchronously; otherwise it runs
  synchronously.
- **`EXITSTAT`**: assigned the processor-dependent exit status if the command
  ran synchronously; **otherwise unchanged**.
- **`CMDSTAT`**:
  - `-1` if command line execution is not supported;
  - `-2` if `WAIT=.false.` was requested but asynchronous execution is not
    supported (in which case the command ran synchronously);
  - a positive value on error;
  - `0` otherwise.
- If an error occurs and `CMDSTAT` is absent, error termination is initiated.

The standard therefore already:

- accepts that a program can start another process asynchronously, and
- tolerates processors that cannot support this, by reporting it through
  `CMDSTAT`.

What it lacks is any way to refer to the process once it has started.

### 2.2 Common workarounds

```fortran
! Signal completion with a sentinel file, then poll for it with INQUIRE.
! The exit status is lost unless the shell writes it to yet another file.
call execute_command_line('my_long_process.exe ; echo $? > done.flag', wait=.false.)
do
    inquire(file='done.flag', exist=done)
    if (done) exit
    call do_some_stuff()          ! no standard SLEEP, so this loop spins
end do

! To stop it: guess its PID with shell tools, then call 'kill' via the shell
call execute_command_line('pkill -f my_long_process.exe')
```

Other approaches:

- **Shell-specific tricks**, such as the above or `start /b` on Windows. These
  are not portable, and they race against each other.
- **Compiler extensions.** gfortran provides `GETPID` and `KILL`, and Intel
  provides `RUNQQ`/`SYSTEMQQ`. None of these is portable, and none of them
  gives the program the identity of the child it started.
- **C interoperability** with `fork`/`posix_spawn`/`waitpid`/`kill` on POSIX
  and `CreateProcess`/`WaitForSingleObject`/`TerminateProcess` on Windows. Two
  separate code paths are needed, and `pid_t`, `HANDLE` and signal numbers all
  have to be described through `BIND(C)`.
- **Libraries.** stdlib's `runasync`/`wait`/`kill` is one example. Each
  library needs a C back end and must work around the runtime it cannot see
  (Section 5.3).

### 2.3 Motivation

Typical uses for asynchronous commands in scientific and engineering codes:

- run an external solver, mesher or post-processor while the main program
  continues, then collect the result;
- enforce a wall-clock limit on an external tool that may hang;
- run a small pool of independent jobs concurrently and wait for all of them;
- drive an interactive tool such as a plotter or viewer, and close it when
  done.

Every mainstream language with a "run a command" facility can also wait for,
check and stop that command:

| Language | Start async | Poll | Wait w/ timeout | Stop | Exit status |
|---|---|---|---|---|---|
| Python | `subprocess.Popen` | `poll()` | `wait(timeout)` | `terminate()`, `kill()` | `returncode` |
| Rust | `Command::spawn` | `Child::try_wait` | `wait` (no timeout in std) | `Child::kill` | `ExitStatus` |
| Go | `exec.Cmd.Start` | — | `Wait`, `CommandContext` | `Process.Kill`, `Signal` | `ProcessState.ExitCode` |
| Julia | `run(cmd; wait=false)` | `process_running` | `wait` | `kill` | `exitcode` |
| **Fortran** | `EXECUTE_COMMAND_LINE(WAIT=.false.)` | — | — | — | — |

## 3. Answers to objections raised in the issue discussion

**"Not every platform has processes. The standard should not bake in host
details."**
The standard has already assumed processes since Fortran 2008: asynchronous
command execution is in the language, and processors that cannot provide it
say so with `CMDSTAT = -2`. This proposal adds nothing new to the model. It
completes an existing feature and degrades in the same way:

- On a processor without asynchronous execution, the command runs
  synchronously, `ID` is still assigned, and `WAIT_FOR_COMMAND` reports
  immediately that the command has completed.
- On a processor that cannot stop a command, `TERMINATE_COMMAND` reports
  `STAT = -1`.

Portable programs written against the new interface therefore run correctly
everywhere, including on processors that do the minimum.

**"Users will want the OS's lower-level, finer-grained API anyway."**
Some will, and nothing here prevents that. The proposal is aimed at the common
case, which the popularity of Python's `subprocess` and of stdlib's API shows
to be large: start a command, check on it, wait with a time limit, stop it,
and get its status. That set of operations is the same on every system that
supports asynchronous commands. Today, doing even this much portably takes
two platform-specific implementations behind a C interface.

**"This is low-level technology that may change."**
Starting a process, waiting for it, and terminating it have been stable
operating-system primitives for decades:

- Unix: `fork`/`exec`/`wait`/`kill`.
- OpenVMS: e.g. `LIB$SPAWN` with no-wait and `SYS$DELPRC`.
- Windows NT: `CreateProcess`/`WaitForSingleObject`/`TerminateProcess`.

The proposal names none of them. It speaks only of "the command", "complete"
and "terminate", and never of PIDs, signals or handles.

## 4. Proposal

### 4.1 Summary

**Tier 1 – core** (directly addresses issue #99):

| Change | Python analogue |
|---|---|
| `EXECUTE_COMMAND_LINE(COMMAND [, WAIT, EXITSTAT, CMDSTAT, CMDMSG, ID])` – new `ID` argument | `p = subprocess.Popen(cmd, shell=True)` |
| `WAIT_FOR_COMMAND(ID [, TIMEOUT, COMPLETED, EXITSTAT, STAT, ERRMSG])` – new | `p.poll()`, `p.wait(timeout)`, `p.returncode` |
| `TERMINATE_COMMAND(ID [, FORCE, STAT, ERRMSG])` – new | `p.terminate()`, `p.kill()` |

**Tier 2 – synchronous conveniences** (could be split into a follow-up
paper). Four new optional arguments to `EXECUTE_COMMAND_LINE`:

| Argument | Python analogue |
|---|---|
| `OUTPUT` – capture standard output | `subprocess.run(..., capture_output=True).stdout` |
| `ERROR` – capture standard error | `.stderr` |
| `INPUT` – supply standard input | `subprocess.run(..., input=...)` |
| `TIMEOUT` – wall-clock limit on synchronous execution | `subprocess.run(..., timeout=...)` |

**Not proposed here** (see [Section 8](#8-future-work-and-out-of-scope)):

- an argument-vector form that bypasses the shell;
- working directory and environment for the child;
- streaming pipes (`communicate`);
- arbitrary signals;
- exposing the operating system's process ID.

All new procedures are intrinsic **subroutines**. Like every intrinsic
subroutine except `MVBITS`, they are impure, so none of them raises purity
questions.

### 4.2 `EXECUTE_COMMAND_LINE`: new argument `ID`

```text
EXECUTE_COMMAND_LINE (COMMAND [, WAIT, EXITSTAT, CMDSTAT, CMDMSG, ID])
```

**`ID`** (optional) shall be an integer scalar with a decimal exponent range
of at least 9. It is an `INTENT(OUT)` argument.

- If the command was started, `ID` is assigned a processor-dependent value
  that identifies the command. This is a *command identifier*, which
  `WAIT_FOR_COMMAND` and `TERMINATE_COMMAND` accept. It is **not** required to
  equal any operating-system process identifier.
- It is assigned whether the command ran asynchronously or synchronously
  (including the `CMDSTAT = -2` case). For a command that ran synchronously,
  the identifier refers to an already completed command.
- If the command could not be started (`CMDSTAT` nonzero other than `-2`),
  `ID` becomes undefined.

**Rules for identifiers:**

- An identifier remains valid until `WAIT_FOR_COMMAND` has reported the
  command as complete. After that it is *released*, and using it again is an
  error condition.
- A processor shall not reuse an identifier value during one execution of the
  program, so that a stale identifier is always detected rather than referring
  to a different command.
- An identifier is meaningful only on the image that executed the
  `EXECUTE_COMMAND_LINE`.

The existing description of `EXITSTAT` is unchanged: it is still not assigned
by an asynchronous `EXECUTE_COMMAND_LINE`. The exit status of an asynchronous
command is obtained from `WAIT_FOR_COMMAND`.

### 4.3 `WAIT_FOR_COMMAND (ID [, TIMEOUT, COMPLETED, EXITSTAT, STAT, ERRMSG])`

**Description.** Waits until the command identified by `ID` completes, or
until a time limit expires. With a zero time limit it only checks the
command's state.

**Class.** Subroutine.

**Arguments.**

| Argument | Type / intent | Meaning |
|---|---|---|
| `ID` | integer scalar, `INTENT(IN)` | A command identifier assigned by `EXECUTE_COMMAND_LINE` that has not been released. |
| `TIMEOUT` (opt.) | real scalar, `INTENT(IN)` | Maximum time to wait, in seconds. Zero or negative means do not wait, just check. If absent, wait until the command completes. |
| `COMPLETED` (opt.) | logical scalar, `INTENT(OUT)` | `.TRUE.` if the command has completed, `.FALSE.` if it was still running when the time limit expired. **Shall be present if `TIMEOUT` is present.** |
| `EXITSTAT` (opt.) | integer scalar, decimal exponent range ≥ 9, `INTENT(INOUT)` | If the command has completed, assigned its processor-dependent exit status (as `EXECUTE_COMMAND_LINE` would for synchronous execution); otherwise unchanged. |
| `STAT` (opt.) | integer scalar, decimal exponent range ≥ 4, `INTENT(OUT)` | `0` on success; a processor-dependent positive value if an error condition occurs. |
| `ERRMSG` (opt.) | character scalar, `INTENT(INOUT)` | On error, assigned a processor-dependent explanatory message; otherwise unchanged. |

**Semantics.**

- If, on return, the command has completed:
  1. `COMPLETED`, if present, is `.TRUE.`;
  2. `EXITSTAT`, if present, is assigned;
  3. the identifier is released, together with any resources the processor
     holds for the command.
- The time limit is measured in wall-clock time. How accurately it is honoured
  is processor dependent. While waiting, the processor should not consume
  processor time (no busy waiting).
- If a command finished because of `TERMINATE_COMMAND` or for some other
  external reason, its exit status is processor dependent. On POSIX systems a
  processor should report a command terminated by signal *n* as `-n`, as
  Python's `returncode` does.
- **Error conditions:** `ID` is not a valid, unreleased identifier on this
  image; or the processor cannot determine the command's state.

  If an error condition occurs and `STAT` is absent, error termination is
  initiated.

**Note.** `WAIT_FOR_COMMAND(id, TIMEOUT=0.0, COMPLETED=done)` is the
equivalent of Python's `poll()`. A positive `TIMEOUT` also gives a polling
loop a way to sleep without spinning: Fortran has no standard `SLEEP`, and
this call blocks for at most the time requested, waking early if the command
completes.

### 4.4 `TERMINATE_COMMAND (ID [, FORCE, STAT, ERRMSG])`

**Description.** Asks for, or forces, termination of the command identified
by `ID`.

**Class.** Subroutine.

**Arguments.**

| Argument | Type / intent | Meaning |
|---|---|---|
| `ID` | integer scalar, `INTENT(IN)` | A command identifier assigned by `EXECUTE_COMMAND_LINE` that has not been released. |
| `FORCE` (opt.) | logical scalar, `INTENT(IN)` | If `.FALSE.` or absent, request orderly termination, which the command may intercept in order to clean up (e.g. `SIGTERM`). If `.TRUE.`, terminate immediately, in a way the command cannot intercept (e.g. `SIGKILL`, `TerminateProcess`). |
| `STAT` (opt.) | integer scalar, decimal exponent range ≥ 4, `INTENT(OUT)` | `0` on success; `-1` if the processor does not support terminating commands; a processor-dependent positive value if an error condition occurs. |
| `ERRMSG` (opt.) | character scalar, `INTENT(INOUT)` | On error, or when `STAT` is `-1`, assigned a processor-dependent message; otherwise unchanged. |

**Semantics.**

- `TERMINATE_COMMAND` does not wait for the command to finish and does not
  release the identifier. A program normally follows it with
  `WAIT_FOR_COMMAND` to collect the exit status and release the identifier.
- If the command has already completed, `TERMINATE_COMMAND` has no effect and
  is not an error.
- If the system has no orderly-termination mechanism, a request for orderly
  termination may be carried out as immediate termination.
- **Process trees.** A command line is typically run through a command
  interpreter, which may itself start further processes. The processor should
  terminate every process it started for the command, together with their
  descendants, as far as it is able (for example, by starting each
  asynchronous command in its own process group or job object). Terminating
  only the command interpreter, and leaving the actual work running, is a
  common defect in hand-written implementations.
- **Error conditions:** `ID` is not a valid, unreleased identifier on this
  image; or the system refuses the request (e.g. for lack of permission).

  If an error condition occurs, or the operation is unsupported, and `STAT`
  is absent, error termination is initiated.

### 4.5 General rules

- **Program termination.** When the program terminates while some commands
  are still running, it is processor dependent whether they keep running. A
  processor should let them continue, which is the current behaviour of
  `WAIT=.false.`. A program that wants them stopped should call
  `TERMINATE_COMMAND` first.
- **Commands that are never waited for.** A program is not required to call
  `WAIT_FOR_COMMAND`. "Fire and forget" remains valid, as it is today.
  Resources for such a command may persist until the program terminates.
- **Concurrency.** These are impure subroutines. They shall not be referenced
  in a `DO CONCURRENT` construct or a pure procedure.

  Calling them on the *same* identifier from several threads at the same time
  (e.g. within OpenMP) is processor dependent. Calling them on *different*
  identifiers at the same time should be supported.
- **Coarrays.** An identifier is local to the image that created it. Passing
  its value to another image does not allow that image to wait for or
  terminate the command.

### 4.6 Tier 2: capturing output, supplying input, and a timeout

The following optional arguments are added to `EXECUTE_COMMAND_LINE`. They
apply only to **synchronous** execution. If `WAIT` is present with the value
`.FALSE.` and any of them is present, an error condition occurs. That
restriction keeps the asynchronous interface simple; asynchronous capture is
left for a later revision (Section 8).

| Argument | Type / intent | Meaning |
|---|---|---|
| `OUTPUT` (opt.) | deferred-length allocatable character scalar, `INTENT(OUT)` | Allocated and assigned everything the command wrote to standard output. If absent, standard output goes where it goes today. |
| `ERROR` (opt.) | deferred-length allocatable character scalar, `INTENT(OUT)` | The same, for standard error. |
| `INPUT` (opt.) | character scalar, `INTENT(IN)` | Supplied to the command as its standard input, followed by end-of-file. If absent, standard input is processor dependent, as today. |
| `TIMEOUT` (opt.) | real scalar, `INTENT(IN)` | Maximum wall-clock time, in seconds. If the command has not completed by then, it is terminated as if by `TERMINATE_COMMAND` with `FORCE=.TRUE.`, `EXITSTAT` is not assigned, and an error condition occurs with `CMDSTAT = -3`. |

**Line terminators.** Captured text is in the default character kind. A
processor should translate the system's line terminators to
`NEW_LINE('a')`, as formatted stream I/O already does, so that captured text
can be split portably.

**`CMDSTAT = -3`.** The new value is negative, like `-1` and `-2`, so that it
can be tested for portably. Unlike them, however, it is an *error condition*:
if `CMDSTAT` is absent, a timeout initiates error termination.

## 5. Overlap with Fortran stdlib

stdlib's `stdlib_system` module was examined at commit `7aee522`
(2026-12-12):

- `src/system/stdlib_system.F90`
- `stdlib_system_subprocess.F90`
- `stdlib_system_subprocess.c`
- the specification in `doc/specs/stdlib_system.md`

It already provides an **experimental** process API. That shows there is
demand, and it gives a usable prototype.

### 5.1 Mapping

| stdlib | This proposal | Notes |
|---|---|---|
| `p = runasync(cmd)` | `call execute_command_line(cmd, wait=.false., id=id)` | stdlib returns a `process_type` object; the proposal uses an integer identifier, like asynchronous I/O `ID=`. |
| `p = run(cmd)` | `call execute_command_line(cmd)` | Already standard. |
| `run(..., want_stdout=.true.)`, `want_stderr`; `p%stdout`, `p%stderr` | `OUTPUT=`, `ERROR=` (Tier 2) | stdlib also captures output from asynchronous runs. The proposal leaves that to a later revision. |
| `run(..., stdin=s)` | `INPUT=` (Tier 2) | |
| `is_running(p)`, `is_completed(p)`, `update(p)` | `WAIT_FOR_COMMAND(id, timeout=0.0, completed=done)` | One procedure replaces three. |
| `wait(p [, max_wait_time])` | `WAIT_FOR_COMMAND(id [, timeout=t, completed=done])` | Same idea. The proposal adds `COMPLETED`, so the caller can tell whether the wait timed out. |
| `p%exit_code` | `EXITSTAT=` of `WAIT_FOR_COMMAND` | |
| `kill(p, success)` | `TERMINATE_COMMAND(id, force=.true., stat=s)` | stdlib only has forced termination (`SIGKILL`/`TerminateProcess`). The proposal adds orderly termination and asks the processor to terminate the whole process tree. |
| `p%pid()` | *(not proposed)* | Open question 3. |
| `elapsed(p)` | *(not proposed)* | Use `SYSTEM_CLOCK`. |
| `callback`, `payload` | *(not proposed)* | Fortran has no event loop to deliver callbacks; stdlib calls them during `update`. |
| `run(args(:))` (argument array, no shell) | *(future work)* | See Section 8. |
| `sleep(millisec)` | *(not proposed)* | `WAIT_FOR_COMMAND`'s `TIMEOUT` covers the polling use. A general standard `SLEEP` would be a separate paper. |

### 5.2 What the proposal adds beyond stdlib

- Integration with the existing intrinsic, instead of a parallel API.
- Orderly as well as forced termination.
- An explicit requirement that the process tree be terminated, not just its
  first process.
- Stale identifiers that are always detected.
- Defined behaviour on processors without asynchronous execution, where
  programs still work.

### 5.3 Why the processor should implement this

Reading stdlib's source (at the commit above) shows what a library has to do
without help from the runtime.

**On POSIX systems, `runasync`:**

1. **forks the running Fortran program itself**;
2. in the child copy, calls `EXECUTE_COMMAND_LINE(..., WAIT=.TRUE.)`, with
   the shell redirecting standard I/O to temporary files;
3. has the child copy exit with the command's status.

`kill` then sends `SIGKILL` to that forked copy of the program. Consequences:

- **Unsafe fork.** Forking a program that holds threads (OpenMP), an MPI
  context, open units or locks is not safe in general.
- **Survivors.** Killing the forked copy does not necessarily stop the shell
  and command it started, which may keep running.
- **Temporary files.** Output passes through temporary files, which must be
  named, cleaned up and protected.

None of this is a criticism of stdlib: a library outside the runtime has no
better options. The compiler's runtime does. It already implements
`EXECUTE_COMMAND_LINE`, so it can use `posix_spawn` with process groups and
pipes, or `CreateProcess` with job objects, directly.

**Recommendation.** stdlib's API is the natural prototype and testbed. We
suggest stdlib keep its richer interface (asynchronous capture, callbacks)
and use the new intrinsics as its back end once they are available.

## 6. Examples

### 6.1 The example from issue #99, using the proposal

This version measures elapsed time with `SYSTEM_CLOCK`. The original example
used `CPU_TIME`, which measures processor time, not wall-clock time.

```fortran
program run_with_deadline
    use, intrinsic :: iso_fortran_env, only: int64
    implicit none
    real, parameter :: max_seconds = 600.0
    integer :: id, exitstat, cmdstat
    integer(int64) :: t0, t, rate
    logical :: done

    call execute_command_line('my_long_process.exe', wait=.false., id=id, cmdstat=cmdstat)
    if (cmdstat /= 0 .and. cmdstat /= -2) error stop 'could not start command'

    call system_clock(t0, rate)
    do
        call do_some_stuff()
        call wait_for_command(id, timeout=0.0, completed=done, exitstat=exitstat)
        if (done) exit
        call system_clock(t)
        if (real(t - t0) / real(rate) > max_seconds) then
            call terminate_command(id)
            call wait_for_command(id, exitstat=exitstat)   ! collect status and release id
            exit
        end if
    end do
    print '(a,i0)', 'exit status: ', exitstat
end program
```

### 6.2 Wait with a deadline, asking politely before forcing

```fortran
integer :: id, ec
logical :: done

call execute_command_line('solver input.nml', wait=.false., id=id)

call wait_for_command(id, timeout=3600.0, completed=done, exitstat=ec)
if (.not. done) then
    call terminate_command(id)                                   ! like SIGTERM
    call wait_for_command(id, timeout=10.0, completed=done, exitstat=ec)
    if (.not. done) then
        call terminate_command(id, force=.true.)                 ! like SIGKILL
        call wait_for_command(id, exitstat=ec)
    end if
end if
```

### 6.3 Run a batch of jobs concurrently and wait for all of them

```fortran
integer, parameter :: n = 8
integer :: ids(n), ec(n), i
character(len=64) :: cmd

do i = 1, n
    write(cmd, '(a,i0)') 'simulate --case ', i
    call execute_command_line(trim(cmd), wait=.false., id=ids(i))
end do
do i = 1, n
    call wait_for_command(ids(i), exitstat=ec(i))
end do
if (any(ec /= 0)) error stop 'one or more cases failed'
```

### 6.4 Capture output (Tier 2)

```fortran
character(:), allocatable :: commit, errtext
integer :: ec

call execute_command_line('git rev-parse --short HEAD', exitstat=ec, &
                          output=commit, error=errtext)
if (ec == 0) print '(2a)', 'built from commit ', commit
```

### 6.5 Synchronous run with a time limit (Tier 2)

```fortran
integer :: ec, cs
character(len=256) :: msg

call execute_command_line('mesher model.geo', exitstat=ec, cmdstat=cs, &
                          cmdmsg=msg, timeout=120.0)
if (cs == -3) then
    print *, 'mesher timed out and was terminated'
else if (cs /= 0) then
    print *, 'mesher could not be run: ', trim(msg)
end if
```

## 7. Python `subprocess` correspondence

| Python | Fortran (this proposal) |
|---|---|
| `subprocess.run(cmd, shell=True)` | `call execute_command_line(cmd, exitstat=ec)` *(existing)* |
| `p = subprocess.Popen(cmd, shell=True)` | `call execute_command_line(cmd, wait=.false., id=id)` |
| `p.poll()` | `call wait_for_command(id, timeout=0.0, completed=done, exitstat=ec)` |
| `p.wait()` | `call wait_for_command(id, exitstat=ec)` |
| `p.wait(timeout=t)` | `call wait_for_command(id, timeout=t, completed=done, exitstat=ec)` |
| `p.terminate()` | `call terminate_command(id)` |
| `p.kill()` | `call terminate_command(id, force=.true.)` |
| `p.returncode` | `EXITSTAT` |
| `run(..., capture_output=True)` → `.stdout`, `.stderr` | `OUTPUT=`, `ERROR=` (Tier 2) |
| `run(..., input=s)` | `INPUT=s` (Tier 2) |
| `run(..., timeout=t)` → `TimeoutExpired` | `TIMEOUT=t` → `CMDSTAT = -3` (Tier 2) |
| `p.pid` | *(not proposed; open question 3)* |
| `Popen(args_list)` (no shell) | *(future work)* |
| `Popen(..., cwd=, env=)` | *(future work)* |
| `p.communicate()`, `p.stdin.write(...)` | *(out of scope)* |
| `p.send_signal(sig)` | *(out of scope)* |
| `run(..., check=True)` | *(not proposed; test `EXITSTAT`)* |

## 8. Future work and out of scope

These items are deliberately left out of this paper so that the core can be
agreed on its own.

- **Argument-vector execution without a shell.** For example,
  `EXECUTE_COMMAND(ARGUMENTS, ...)`, where each element of a character array
  is one argument and trailing blanks are removed. This avoids quoting
  problems and shell-injection hazards (Python's `shell=False`, stdlib's
  `run(args(:))`). It needs a separate design because Fortran character arrays
  have elements of equal length.
- **Asynchronous capture.** `OUTPUT`/`ERROR` on `WAIT_FOR_COMMAND` for
  commands started with `WAIT=.false.`. Pipes must then be drained while the
  command runs, to avoid deadlock.
- **Working directory and environment** for the command (Python's `cwd=` and
  `env=`). Closely related to the companion filesystem proposal.
- **Out of scope:**
  - streaming, bidirectional pipes;
  - arbitrary signals;
  - process priority, affinity and resource limits;
  - inspecting processes the program did not start.

## 9. Open questions for the committee

1. **Integer identifier or opaque type?** The proposal uses an integer, like
   asynchronous I/O `ID=`. An opaque `COMMAND_TYPE` in `ISO_FORTRAN_ENV`
   (like `TEAM_TYPE`) could carry state and allow finalization, but it adds
   machinery. Which does the committee prefer?
2. **Names.** Possible names: `WAIT_FOR_COMMAND`/`TERMINATE_COMMAND`,
   `COMMAND_WAIT`/`COMMAND_TERMINATE`, or `WAIT_COMMAND_LINE`/
   `TERMINATE_COMMAND_LINE` (which match `EXECUTE_COMMAND_LINE`). Could a
   `COMMAND=` specifier on the existing `WAIT` statement be used instead of a
   new subroutine?
3. **Operating-system process ID.** Should an optional `PID=` output expose
   the OS identifier, for logging or for use with OS tools? It would be
   processor dependent and possibly meaningless on some systems.
4. **Exit status of terminated commands.** Should there be an optional
   logical output, such as `TERMINATED=`, that tells normal exit apart from
   termination, rather than relying on the `-n` signal convention?
5. **Releasing without waiting.** Should there be a way to release an
   identifier for a command the program no longer cares about, without
   waiting for it (a "detach")?
6. **Tier 2 timeout as an error.** Is `CMDSTAT = -3` with error-termination
   semantics right, or should a timeout be a non-error outcome reported only
   through `CMDSTAT`?
7. **Line terminators in captured output.** Should translation to
   `NEW_LINE('a')` be required, recommended (as proposed), or left processor
   dependent?

## 10. Implementation feasibility

**POSIX.**

- Start the command with `posix_spawn` (or `fork`/`exec`) via `/bin/sh -c`,
  in a new process group (`setpgid` or `POSIX_SPAWN_SETPGROUP`).
- Poll with `waitpid(..., WNOHANG)`. Wait with a timeout using `waitpid` and
  `SIGCHLD`, or `pidfd_open` + `poll` on Linux, or `kqueue` `EVFILT_PROC` on
  BSD/macOS.
- Terminate with `killpg(pgid, SIGTERM)` or `killpg(pgid, SIGKILL)`.
- Capture output with `pipe` + `poll`.

**Windows.**

- Start with `CreateProcessW` via `cmd.exe /c`, assigning the process to a job
  object.
- Poll and wait with `WaitForSingleObject(hProcess, ms)`; get the status with
  `GetExitCodeProcess`.
- Terminate with `TerminateJobObject` (forced), or with
  `GenerateConsoleCtrlEvent(CTRL_BREAK_EVENT)` as a best-effort orderly
  request.
- Capture output with anonymous pipes.

**Existing code.** Every processor that supports `WAIT=.false.` already
contains the code that starts the command. The new work is keeping the
process handle and exposing wait/terminate on it.

## 11. References

1. j3-fortran/fortran_proposals issue #99, *Extension to
   EXECUTE_COMMAND_LINE*:
   <https://github.com/j3-fortran/fortran_proposals/issues/99>
2. j3-fortran/fortran_proposals issue #104, *Standard library proposals*:
   <https://github.com/j3-fortran/fortran_proposals/issues/104>. Issue #99 was
   suggested there as a candidate for library prototyping, which stdlib has
   since done.
3. Python `subprocess` module:
   <https://docs.python.org/3/library/subprocess.html>
4. Fortran stdlib, `src/system/`:
   <https://github.com/fortran-lang/stdlib/tree/master/src/system> (commit
   `7aee522`), and the specification `doc/specs/stdlib_system.md`.
5. Rust `std::process` (`Command`, `Child`); Go `os/exec`; Julia `Base.run`,
   `process_running`, `kill`.
6. GNU Fortran extensions `GETPID`, `KILL`, `SYSTEM`; Intel Fortran `IFPORT`
   `RUNQQ`, `SYSTEMQQ`.
7. Companion paper: *Standard Filesystem Access for Fortran* (`proposal.md` in
   this repository).
