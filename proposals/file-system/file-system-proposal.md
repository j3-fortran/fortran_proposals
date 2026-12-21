# Proposal: Standard Filesystem Access for Fortran

```text
To:      J3 / WG5
From:    Jacob Williams
Subject: Filesystem and directory access intrinsics
Date:    2026-12-20
Status:  Draft for discussion
Refs:    j3-fortran/fortran_proposals#100
```

## 1. Introduction

Fortran can read and write files, but it has no standard way to work with the
filesystem around them. A conforming program cannot portably:

- create or delete a directory,
- tell whether a path is a directory,
- list the contents of a directory, or walk a directory tree,
- rename, move or copy a file,
- get or change the current working directory,
- get a file's size in bytes or its modification time,
- turn a relative path into an absolute one, or split a path into its parts.

Nearly every other general-purpose language has these as part of its standard
library: C++ (`std::filesystem`, standardized in ISO/IEC 14882:2017), Python
(`os`, `os.path`, `shutil`, `pathlib`), Rust (`std::fs`, `std::path`), Go
(`os`, `path/filepath`), Julia (`Base.Filesystem`), and MATLAB (`mkdir`, `dir`,
`exist`). Fortran programs work around the gap with compiler extensions, calls
to `EXECUTE_COMMAND_LINE`, platform-specific C interop, or third-party
libraries. None of these is portable across both compilers and operating
systems.

This paper proposes a small, coherent set of filesystem procedures, named
constants and derived types, delivered as a new intrinsic module. It was
motivated by community issue
[j3-fortran/fortran_proposals#100](https://github.com/j3-fortran/fortran_proposals/issues/100)
("File system and directory access"). Its design draws on Python's
[`os`](https://docs.python.org/3/library/os.html) module and on the experience
of the Fortran Standard Library (stdlib), whose `stdlib_system` module already
prototypes part of this functionality (see [Section 4](#4-overlap-with-fortran-stdlib)).

## 2. The status quo

### 2.1 What the standard provides today

| Need | Current standard facility | Limitation |
|---|---|---|
| Does a file exist? | `INQUIRE(FILE=f, EXIST=e)` | Result for a **directory** is processor dependent. Some compilers return `.true.`, others `.false.` (stdlib's own source works around Intel returning `.false.`). |
| Delete a file | `OPEN` then `CLOSE(u, STATUS='DELETE')` | Indirect; requires a free unit; fails for files that cannot be opened; cannot delete directories. |
| File size | `INQUIRE(FILE=f, SIZE=s)` | Reported in *file storage units*, not bytes; may be `-1`. |
| Read/write permission | `INQUIRE(FILE=f, READ=r, WRITE=w)` | May return `'UNKNOWN'`. |
| Temporary file | `OPEN(STATUS='SCRATCH')` | No name, so it cannot be passed to another program or reopened. |
| Run a shell command | `EXECUTE_COMMAND_LINE` | Shell-dependent syntax, slow, poor error reporting, quoting/injection hazards. |
| Environment | `GET_ENVIRONMENT_VARIABLE` | Read-only. |

There is nothing at all for: creating or removing directories, listing
directories, renaming, copying, the working directory, symbolic links,
modification times, or path manipulation.

### 2.2 Common workarounds

```fortran
! Create a directory: only works where a POSIX (or cmd.exe) shell is present
call execute_command_line('mkdir -p results/run_001', exitstat=istat)

! "Is this a directory?": works on some compilers, not on others
inquire(file='results/.', exist=isdir)

! List a directory: shell out, redirect to a file, then read the file back
call execute_command_line('ls data > files.txt')
```

Other common approaches:

- **Compiler extensions.** gfortran provides `CHDIR`, `GETCWD`, `RENAME`,
  `UNLINK`, `STAT`/`LSTAT`, `ACCESS`, `CHMOD`, `LINK`, `SYMLNK`. Intel's
  `IFPORT` provides `MAKEDIRQQ`, `DELDIRQQ`, `CHANGEDIRQQ`, `GETFILEINFOQQ`,
  `RENAMEFILEQQ`, `FULLPATHQQ`, and the `INQUIRE(DIRECTORY=...)` extension.
  Names, argument lists and semantics all differ.
- **C interoperability** with POSIX (`mkdir`, `opendir`/`readdir`, `stat`).
  This does not work on Windows, and `struct stat` and `struct dirent` have
  layouts that `BIND(C)` cannot describe portably.
- **Libraries**: stdlib (`stdlib_system`), fpm's internal `fpm_filesystem`
  module, and the standalone `fortran-filesystem` / `ffilesystem` library,
  which wraps C++ `std::filesystem`. Each mature Fortran project ends up
  writing or vendoring one of these, usually with a C or C++ back end that
  complicates the build.

### 2.3 Why this belongs in the standard

1. **It is a basic capability.** Scientific workflows create output trees,
   scan input directories, check timestamps, and stage files. Code that does
   this today either breaks on some platforms or depends on something outside
   the standard.
2. **The processor is best placed to implement it.** The Fortran runtime
   already maps `FILE=` names to OS paths, handles character encodings, and
   knows which files are connected to units. A library cannot see any of this.
   For example, it cannot tell whether a file it is about to delete is still
   open on a unit.
3. **It needs no extra build tooling.** Library solutions need a C/C++
   compiler and a build system that can mix languages. An intrinsic module is
   available to every program.
4. **The design question is settled.** C++17 showed that a portable,
   standardized filesystem API across POSIX and Windows is achievable, and
   every major Fortran compiler already ships a runtime that makes these
   system calls.

## 3. Proposal

### 3.1 Packaging: a new intrinsic module

We propose a new intrinsic module, **`ISO_FORTRAN_FILESYSTEM`**, rather than
new generic intrinsic procedures. Reasons:

- The feature needs named constants and derived types as well as procedures.
  Existing precedents for this are `ISO_C_BINDING`, `IEEE_ARITHMETIC`, and
  `ISO_FORTRAN_ENV` (`LOCK_TYPE`, `EVENT_TYPE`, `TEAM_TYPE`).
- Several natural names (`RENAME`, `STAT`, `CHDIR`, `GETCWD`) are already
  vendor-extension intrinsics with incompatible interfaces. Names from a module
  can only be reached through `USE`, can be renamed (`USE ..., ONLY: fs_rename
  => rename`), and do not interfere with existing code.
- Many of the procedures depend on, or change, external state. Putting them in
  a module avoids having to amend the rule that all standard intrinsic
  functions are pure (see [Section 3.3](#33-general-rules)).

```fortran
use, intrinsic :: iso_fortran_filesystem
```

### 3.2 Summary of contents

**Tier 1 – core** (proposed for the next revision):

| Category | Entity | Kind | Python analogue |
|---|---|---|---|
| Inquiry | `PATH_EXISTS(path [, follow_symlinks])` | impure function | `os.path.exists`, `os.path.lexists` |
| | `IS_FILE(path)` | impure function | `os.path.isfile` |
| | `IS_DIRECTORY(path)` | impure function | `os.path.isdir` |
| | `IS_SYMLINK(path)` | impure function | `os.path.islink` |
| | `FILE_TYPE(path [, follow_symlinks])` | impure function | `stat.S_IFMT(os.stat(p).st_mode)` |
| | `GET_FILE_INFO(path, info [, follow_symlinks, stat, errmsg])` | subroutine | `os.stat`, `os.lstat` |
| Directories | `MAKE_DIRECTORY(path [, parents, stat, errmsg])` | subroutine | `os.mkdir`, `os.makedirs` |
| | `DELETE_DIRECTORY(path [, recursive, stat, errmsg])` | subroutine | `os.rmdir`, `shutil.rmtree` |
| | `LIST_DIRECTORY(path, entries [, pattern, recursive, follow_symlinks, stat, errmsg])` | subroutine | `os.listdir`, `os.scandir`, `os.walk`, `glob.glob` |
| | `GET_WORKING_DIRECTORY(path [, stat, errmsg])` | subroutine | `os.getcwd` |
| | `SET_WORKING_DIRECTORY(path [, stat, errmsg])` | subroutine | `os.chdir` |
| Files | `DELETE_FILE(path [, stat, errmsg])` | subroutine | `os.remove`, `os.unlink` |
| | `RENAME(source, destination [, overwrite, stat, errmsg])` | subroutine | `os.rename`, `os.replace` |
| | `COPY_FILE(source, destination [, overwrite, stat, errmsg])` | subroutine | `shutil.copyfile` |
| Paths | `JOIN_PATH(base, component)` | pure function | `os.path.join` |
| | `BASE_NAME(path)` | pure function | `os.path.basename` |
| | `DIRECTORY_NAME(path)` | pure function | `os.path.dirname` |
| | `FILE_EXTENSION(path)` | pure function | `os.path.splitext(p)[1]` |
| | `STEM(path)` | pure function | `pathlib.PurePath.stem` |
| | `NORMALIZE_PATH(path)` | pure function | `os.path.normpath` |
| | `IS_ABSOLUTE_PATH(path)` | pure function | `os.path.isabs` |
| | `ABSOLUTE_PATH(path)` | impure function | `os.path.abspath` |
| | `CANONICAL_PATH(path, canonical [, stat, errmsg])` | subroutine | `os.path.realpath(strict=True)` |
| Constants | `PATH_SEPARATOR` | `CHARACTER(1)` constant | `os.sep` |
| | `FILE_TYPE_*` | integer constants | `stat.S_IF*` |
| | `STAT_FS_*` | integer constants | `errno.*` / `OSError` subclasses |
| Types | `FILE_INFO_TYPE` | derived type | `os.stat_result` |
| | `DIRECTORY_ENTRY_TYPE` | derived type | `os.DirEntry` |

**Tier 2 – extended** (proposed, could be split into a follow-up paper):

| Entity | Python analogue |
|---|---|
| `DIRECTORY_STREAM_TYPE`, `OPEN_DIRECTORY`, `READ_DIRECTORY`, `CLOSE_DIRECTORY` | `os.scandir` (lazy iteration) |
| `MAKE_SYMLINK(target, link [, stat, errmsg])` | `os.symlink` |
| `READ_SYMLINK(link, target [, stat, errmsg])` | `os.readlink` |
| `MAKE_HARD_LINK(target, link [, stat, errmsg])` | `os.link` |
| `GET_TEMPORARY_DIRECTORY(path [, stat, errmsg])` | `tempfile.gettempdir` |
| `MAKE_TEMPORARY_DIRECTORY(path [, prefix, stat, errmsg])` | `tempfile.mkdtemp` |
| `SET_MODIFICATION_TIME(path [, time, stat, errmsg])` | `os.utime` (`touch`) |
| `GET_DISK_SPACE(path, total, free, available [, stat, errmsg])` | `shutil.disk_usage` |

**Out of scope** for this paper: ownership and ACLs (`os.chown`), setting
permission bits (`os.chmod`), file locking, change notification, memory
mapping, process creation, and setting environment variables. These are
either too platform-specific or belong in separate proposals.

### 3.3 General rules

These rules apply to every procedure in the module unless the procedure's
specification says otherwise.

**Path arguments.**

- A *path* argument is a scalar of type character with default kind. A
  processor may also accept other character kinds, for example
  `ISO_10646`, which it converts to the operating system's native path
  encoding.
- Trailing blanks are ignored, exactly as for the `FILE=` specifier of `OPEN`
  and `INQUIRE`. (A consequence, shared with `OPEN`, is that a filename ending
  in a blank cannot be named.)
- How a path is interpreted is processor dependent, but it shall be the same
  interpretation used for `FILE=` in `OPEN`. A path that names a file in
  `OPEN(FILE=...)` names the same file here, and vice versa.
- A relative path is resolved against the current working directory (see
  `SET_WORKING_DIRECTORY`).
- On Windows a processor should accept both `/` and `\` as separators.

**Character results.** Character outputs that are dummy arguments
(`GET_WORKING_DIRECTORY`, `CANONICAL_PATH`, …) shall be deferred-length
allocatable. The processor allocates them to exactly the length of the value,
in line with the Fortran 2023 treatment of deferred-length `ERRMSG` and
`IOMSG`. Character function results have deferred length.

**Error handling.** This follows the `STAT=` / `ERRMSG=` convention of
`ALLOCATE` and the image-control statements.

- Every subroutine that can fail has optional `STAT` (integer, `INTENT(OUT)`)
  and `ERRMSG` (character, `INTENT(INOUT)`) arguments.
- On success, `STAT` is set to zero and `ERRMSG` is unchanged.
- On error, `STAT` is set to a positive value. If the error matches one of the
  `STAT_FS_*` constants, it is set to that constant; otherwise it is set to a
  processor-dependent positive value distinct from all of them. `ERRMSG` is
  given an explanatory message, which a processor should base on the
  operating system's description of the error (e.g. `strerror`).
- If an error occurs and `STAT` is not present, error termination is
  initiated.
- The inquiry functions (`PATH_EXISTS`, `IS_FILE`, `IS_DIRECTORY`,
  `IS_SYMLINK`, `FILE_TYPE`) never initiate error termination. If the path
  cannot be examined they return `.false.` or `FILE_TYPE_NONE`, matching
  `os.path.exists`.

**Purity and concurrency.**

- The path-manipulation functions (`JOIN_PATH`, `BASE_NAME`, …,
  `IS_ABSOLUTE_PATH`) are pure. They look only at the string and never at
  the filesystem.
- All other procedures are impure. They shall not be referenced inside a
  pure procedure or a `DO CONCURRENT` construct.
- Filesystem operations are not atomic with respect to other processes,
  except where a procedure says otherwise (`RENAME`). A program that tests and
  then acts (e.g. `PATH_EXISTS` followed by `MAKE_DIRECTORY`) can race with
  other processes, so it should rely on `STAT` rather than on a prior test.

**Coarrays and threads.** The working directory belongs to the operating
system process. Whether `SET_WORKING_DIRECTORY` executed on one image affects
any other image is processor dependent. A portable program calls it on every
image, or on none.

**Systems without a hierarchical filesystem.** A processor that cannot support
an operation sets `STAT` to `STAT_FS_UNSUPPORTED`. This allows conforming
implementations on embedded or restricted targets.

**Interaction with I/O units.**

- `DELETE_FILE`, `RENAME`, and `DELETE_DIRECTORY` with `RECURSIVE=.TRUE.`
  shall not operate on a file that is connected to a unit. If they would, an
  error condition with `STAT_FS_FILE_CONNECTED` occurs.
- `SET_WORKING_DIRECTORY` does not affect units that are already connected.
- Whether `INQUIRE(NAME=)` for such a unit reports the old relative name is
  processor dependent.

### 3.4 Named constants

All of the following are scalar default integer named constants. Their values
are processor dependent and distinct within each group. The `STAT_FS_*` values
are positive, and they differ from `IOSTAT_END`, `IOSTAT_EOR`, and the
`STAT_*` constants of `ISO_FORTRAN_ENV`.

| Constant | Meaning |
|---|---|
| `FILE_TYPE_NONE` | The path does not exist, or cannot be examined |
| `FILE_TYPE_REGULAR` | Regular file |
| `FILE_TYPE_DIRECTORY` | Directory |
| `FILE_TYPE_SYMLINK` | Symbolic link (only reported when links are not followed) |
| `FILE_TYPE_OTHER` | Exists, but is something else (device, FIFO, socket, …) |

| Constant | Condition | POSIX analogue |
|---|---|---|
| `STAT_FS_NOT_FOUND` | Path, or a parent directory in it, does not exist | `ENOENT` |
| `STAT_FS_EXISTS` | Destination already exists | `EEXIST` |
| `STAT_FS_PERMISSION` | Permission denied | `EACCES`, `EPERM` |
| `STAT_FS_NOT_DIRECTORY` | A directory was required | `ENOTDIR` |
| `STAT_FS_IS_DIRECTORY` | A non-directory was required | `EISDIR` |
| `STAT_FS_NOT_EMPTY` | Directory not empty | `ENOTEMPTY` |
| `STAT_FS_CROSS_DEVICE` | Rename across filesystems | `EXDEV` |
| `STAT_FS_FILE_CONNECTED` | File is connected to a Fortran unit | — |
| `STAT_FS_UNSUPPORTED` | Operation not supported by processor or filesystem | `ENOTSUP` |

`PATH_SEPARATOR` is a `CHARACTER(1)` named constant holding the preferred
separator for the target system: `'/'` on POSIX and `'\'` on Windows.

### 3.5 Derived types

All components have default initialization, so a variable that is declared
but never set holds well-defined values.

```fortran
type :: file_info_type
    integer         :: type = FILE_TYPE_NONE ! one of FILE_TYPE_*
    integer(int64)  :: size = -1             ! size in bytes; -1 if not meaningful
    integer(int64)  :: modification_time = 0 ! ns since 1970-01-01T00:00:00Z
    integer(int64)  :: access_time = 0       ! ns since 1970-01-01T00:00:00Z
    integer         :: permissions = 0       ! POSIX mode bits (low 12 bits); processor dependent elsewhere
    logical         :: readable   = .false.  ! by the executing program
    logical         :: writable   = .false.
    logical         :: executable = .false.  ! for a directory: can be searched
end type

type :: directory_entry_type
    character(:), allocatable :: name  ! name relative to the listed directory
    character(:), allocatable :: path  ! JOIN_PATH(listed directory, name)
    integer :: type = FILE_TYPE_NONE   ! FILE_TYPE_*, symbolic links not followed
end type
```

Times are 64-bit integer nanoseconds since the POSIX epoch. This avoids a
processor-dependent epoch, can be compared directly, and covers the years
1678–2262. The resolution actually available is processor dependent.
(`int64` here means an integer kind of at least 64 bits; the module would
define its own kind parameter if `ISO_FORTRAN_ENV` is not available.)

## 4. Overlap with Fortran stdlib

stdlib (`src/system/stdlib_system.F90`, `stdlib_system_path.f90`, and C back
end `stdlib_system.c`, examined at commit `7aee522`, 2026-12-12) already
provides an **experimental** subset of this functionality. This proposal is
designed so that stdlib can serve as a reference implementation and as a
migration path.

### 4.1 Mapping

| stdlib (`stdlib_system`) | This proposal | Notes / differences |
|---|---|---|
| `exists(path, err)` → `fs_type_*` | `FILE_TYPE(path, follow_symlinks=.false.)`, `PATH_EXISTS` | stdlib's `exists` returns a type code (it does not follow links). The proposal separates the logical test from the type query, and makes link-following selectable. |
| `fs_type_unknown`, `fs_type_regular_file`, `fs_type_directory`, `fs_type_symlink` | `FILE_TYPE_NONE`, `_REGULAR`, `_DIRECTORY`, `_SYMLINK`, `_OTHER` | The proposal adds `_OTHER`, so that "exists but is a device or FIFO" differs from "does not exist". |
| `is_file(path)` | `IS_FILE(path)` | Same semantics (follows links). |
| `is_directory(path)` | `IS_DIRECTORY(path)` | Same semantics (follows links). |
| `is_symlink(path)` | `IS_SYMLINK(path)` | Same. |
| `make_directory(path, err)` | `MAKE_DIRECTORY(path)` | — |
| `make_directory_all(path, err)` | `MAKE_DIRECTORY(path, parents=.true.)` | The proposal merges the two into one procedure, like `mkdir -p`. |
| `remove_directory(path, err)` | `DELETE_DIRECTORY(path)` | The proposal adds `RECURSIVE=`. Its name follows the `CLOSE(STATUS='DELETE')` vocabulary. |
| `delete_file(path, err)` | `DELETE_FILE(path)` | stdlib treats a missing file as success. The proposal reports `STAT_FS_NOT_FOUND`, which the caller may ignore. stdlib's version is built on `OPEN` and `CLOSE(STATUS='DELETE')`. |
| `get_cwd(cwd, err)` | `GET_WORKING_DIRECTORY(path)` | — |
| `set_cwd(path, err)` | `SET_WORKING_DIRECTORY(path)` | — |
| `path_sep()` | `PATH_SEPARATOR` | Function in stdlib; named constant here. |
| `join_path(p1, p2)`, `join_path(p(:))`, `operator(/)` | `JOIN_PATH(base, component)` | The array form and `operator(/)` are not proposed. Character arrays need equal-length elements, and an intrinsic module defining `/` for character operands would be surprising. Libraries can still offer both. |
| `split_path(p, head, tail)` | `DIRECTORY_NAME`, `BASE_NAME` | The proposal offers two functions instead of a subroutine. |
| `base_name(p)` | `BASE_NAME(path)` | Same. |
| `dir_name(p)` | `DIRECTORY_NAME(path)` | Same. |
| `null_device()` | *(not proposed; candidate addition)* | Could be added as a named constant or function. |
| `set_environment_variable`, `delete_environment_variable` | *(out of scope)* | Environment variables, not the filesystem; deserves its own paper to complement `GET_ENVIRONMENT_VARIABLE`. |
| `run`, `runasync`, `process_type`, `sleep`, `OS_TYPE`, `load_library` | *(out of scope)* | Process and OS facilities. |
| Error type `state_type` / `FS_ERROR` | `STAT=` / `ERRMSG=` with `STAT_FS_*` | A standard cannot depend on stdlib's error type. `STAT`/`ERRMSG` is the established intrinsic convention. |

### 4.2 Gaps: in this proposal but not in stdlib

At the commit examined, stdlib has **no** facility for:

- **listing a directory**, recursively or not, and no glob matching — the most
  frequently requested missing feature
- renaming or moving files and directories
- copying files
- file metadata (size in bytes, modification and access times, permissions)
- recursive directory deletion
- absolute and canonical paths, normalization, `IS_ABSOLUTE_PATH`, file
  extension and stem
- symbolic link creation or reading, and hard links
- temporary directories
- disk space

### 4.3 Why standardize when stdlib exists?

stdlib is the right place to prototype and to try out names. Standardization
adds things a library cannot provide:

- **Universal availability.** It works with no dependency, no C compiler, and
  no build-system support.
- **Integration with the I/O runtime.** The processor can refuse to delete a
  file that is still connected to a unit, and it uses one path interpretation
  for both `OPEN` and these procedures.
- **Character kinds.** The processor, not user C glue, converts `ISO_10646`
  path names to the OS encoding.
- **Stability.** stdlib's system API is still marked *experimental*. A
  standard interface lets compiler vendors and library authors converge.

We recommend that stdlib align its names and semantics with whatever J3
adopts, keeping its own versions as thin wrappers where they add value (e.g.
`operator(/)`, `state_type` error handling).

## 5. Detailed specifications

The descriptions below are written in the style of the standard's intrinsic
procedure clause, but they are not yet edits to it. `path`, `source`,
`destination`, `target` and `link` follow the path rules in
[Section 3.3](#33-general-rules). `stat` and `errmsg` follow the error rules
there.

### 5.1 Inquiry

#### `PATH_EXISTS (PATH [, FOLLOW_SYMLINKS])`

- **Class:** Impure function.
- **FOLLOW_SYMLINKS** (optional): logical scalar, default `.TRUE.`.
- **Result:** Default logical scalar. `.TRUE.` if `PATH` names an existing
  filesystem object. If `FOLLOW_SYMLINKS` is `.TRUE.`, a symbolic link whose
  target does not exist (a dangling link) gives `.FALSE.`; if it is
  `.FALSE.`, the link itself is tested.
- Gives `.FALSE.` if existence cannot be determined, for example because
  permission is denied.

#### `IS_FILE (PATH)`, `IS_DIRECTORY (PATH)`, `IS_SYMLINK (PATH)`

- **Class:** Impure function.
- **Result:** Default logical scalar.
  - `IS_FILE` is `.TRUE.` if `PATH`, after following symbolic links, is a
    regular file.
  - `IS_DIRECTORY` is `.TRUE.` if, after following links, it is a directory.
  - `IS_SYMLINK` is `.TRUE.` if `PATH` itself is a symbolic link.

#### `FILE_TYPE (PATH [, FOLLOW_SYMLINKS])`

- **Class:** Impure function.
- **FOLLOW_SYMLINKS** (optional): default `.TRUE.`.
- **Result:** Default integer scalar, one of the `FILE_TYPE_*` constants. The
  result is `FILE_TYPE_SYMLINK` only when `FOLLOW_SYMLINKS` is `.FALSE.`.

#### `GET_FILE_INFO (PATH, INFO [, FOLLOW_SYMLINKS, STAT, ERRMSG])`

- **Class:** Subroutine.
- **INFO:** `TYPE(FILE_INFO_TYPE)`, `INTENT(OUT)`. Set to the metadata of the
  object named by `PATH`, or of the link itself if `FOLLOW_SYMLINKS` is
  `.FALSE.`.
- **Errors:** `STAT_FS_NOT_FOUND`, `STAT_FS_PERMISSION`.
- `INFO%SIZE` is the size in bytes for a regular file. For other types it is
  processor dependent and may be `-1`.

### 5.2 Directories

#### `MAKE_DIRECTORY (PATH [, PARENTS, STAT, ERRMSG])`

- **Class:** Subroutine.
- **PARENTS** (optional): logical scalar, default `.FALSE.`.
- Creates the directory `PATH` with processor-dependent default permissions.
- If `PARENTS` is `.TRUE.`, missing parent directories are created as well,
  and it is not an error if `PATH` already exists as a directory.
- **Errors:**
  - `STAT_FS_EXISTS`: `PATH` already exists and `PARENTS` is absent or
    `.FALSE.`, or `PATH` exists and is not a directory.
  - `STAT_FS_NOT_FOUND`: a parent is missing and `PARENTS` is `.FALSE.`.
  - `STAT_FS_PERMISSION`.

#### `DELETE_DIRECTORY (PATH [, RECURSIVE, STAT, ERRMSG])`

- **Class:** Subroutine.
- **RECURSIVE** (optional): logical scalar, default `.FALSE.`.
- Without `RECURSIVE`, the directory must be empty.
- With `RECURSIVE=.TRUE.`, the directory and everything in it are deleted.
- Symbolic links inside the tree are deleted; **their targets are never
  followed or deleted.** If `PATH` itself is a symbolic link, an error occurs
  with `STAT_FS_NOT_DIRECTORY`.
- If an error occurs partway through a recursive deletion, the part of the
  tree already deleted stays deleted.
- **Errors:** `STAT_FS_NOT_FOUND`, `STAT_FS_NOT_DIRECTORY`,
  `STAT_FS_NOT_EMPTY`, `STAT_FS_PERMISSION`, `STAT_FS_FILE_CONNECTED`.

#### `LIST_DIRECTORY (PATH, ENTRIES [, PATTERN, RECURSIVE, FOLLOW_SYMLINKS, STAT, ERRMSG])`

- **Class:** Subroutine.
- **ENTRIES:** `TYPE(DIRECTORY_ENTRY_TYPE)`, rank one, allocatable,
  `INTENT(OUT)`. Allocated with one element per entry found. Its size is zero
  if there are none. The special entries `.` and `..` are never included.
- **PATTERN** (optional): character scalar. Only entries whose `NAME` (the
  final component, for recursive listings) matches are returned. Pattern
  syntax:
  - `*` matches any sequence of characters,
  - `?` matches one character,
  - `[...]` matches one character from a set.

  Whether matching is case sensitive is processor dependent (it should follow
  the filesystem). Directories are searched whether or not their names match.
- **RECURSIVE** (optional): default `.FALSE.`. If `.TRUE.`, the entries of all
  subdirectories are included. `NAME` is then the path relative to `PATH`.
- **FOLLOW_SYMLINKS** (optional): default `.FALSE.`. Only affects recursion.
  If `.TRUE.`, the listing descends into symbolic links to directories; the
  processor shall not visit the same directory twice, so cycles terminate.
- **Order** of `ENTRIES` is processor dependent. A program that needs an order
  shall sort the entries itself.
- **Errors:** `STAT_FS_NOT_FOUND`, `STAT_FS_NOT_DIRECTORY`,
  `STAT_FS_PERMISSION`.
- This replaces `os.listdir`, `os.scandir`, `os.walk`, and `glob.glob` for the
  common case. For very large trees, see the Tier 2 directory streams.

#### `GET_WORKING_DIRECTORY (PATH [, STAT, ERRMSG])`

- **Class:** Subroutine.
- **PATH:** deferred-length allocatable character, `INTENT(OUT)`. Set to the
  absolute path of the current working directory.

#### `SET_WORKING_DIRECTORY (PATH [, STAT, ERRMSG])`

- **Class:** Subroutine.
- Makes `PATH` the current working directory. Later relative paths, including
  those in `OPEN(FILE=)` and `INQUIRE(FILE=)`, are resolved against it.
- **Errors:** `STAT_FS_NOT_FOUND`, `STAT_FS_NOT_DIRECTORY`,
  `STAT_FS_PERMISSION`.

### 5.3 Files

#### `DELETE_FILE (PATH [, STAT, ERRMSG])`

- **Class:** Subroutine.
- Removes the file named by `PATH`. If `PATH` is a symbolic link, the link is
  removed, not its target.
- **Errors:**
  - `STAT_FS_NOT_FOUND`.
  - `STAT_FS_IS_DIRECTORY`: use `DELETE_DIRECTORY` instead.
  - `STAT_FS_PERMISSION`.
  - `STAT_FS_FILE_CONNECTED`: the file is connected to a unit.

#### `RENAME (SOURCE, DESTINATION [, OVERWRITE, STAT, ERRMSG])`

- **Class:** Subroutine.
- **OVERWRITE** (optional): default `.FALSE.`.
- Renames or moves a file or directory.
- If `DESTINATION` exists:
  - and `OVERWRITE` is `.TRUE.` and both are files, `DESTINATION` is replaced;
  - and `OVERWRITE` is absent or `.FALSE.`, an error occurs with
    `STAT_FS_EXISTS`.
- When `OVERWRITE` is `.TRUE.` and the processor is capable of it, the
  replacement should be atomic. Another process then sees either the old or
  the new `DESTINATION`, never neither. This is the standard pattern for
  safely updating a file: write a temporary file, then rename it over the
  original.
- The processor is not required to move data between filesystems. Doing so
  gives `STAT_FS_CROSS_DEVICE`; use `COPY_FILE` and `DELETE_FILE` instead.
- **Errors:** `STAT_FS_NOT_FOUND`, `STAT_FS_EXISTS`, `STAT_FS_CROSS_DEVICE`,
  `STAT_FS_PERMISSION`, `STAT_FS_FILE_CONNECTED`.

#### `COPY_FILE (SOURCE, DESTINATION [, OVERWRITE, STAT, ERRMSG])`

- **Class:** Subroutine.
- **OVERWRITE** (optional): default `.FALSE.`.
- Copies the contents of the regular file `SOURCE` (following symbolic links)
  to `DESTINATION`.
- Whether permissions and timestamps are copied is processor dependent.
- **Errors:**
  - `STAT_FS_NOT_FOUND`.
  - `STAT_FS_EXISTS`: `DESTINATION` exists and `OVERWRITE` is not `.TRUE.`.
  - `STAT_FS_IS_DIRECTORY`: `SOURCE` or `DESTINATION` is a directory.
  - `STAT_FS_PERMISSION`.

### 5.4 Paths

The pure functions below act on strings only; they never consult the
filesystem. Each result is a deferred-length character scalar of the same kind
as the argument.

| Function | Result | Examples (POSIX) |
|---|---|---|
| `JOIN_PATH(BASE, COMPONENT)` | `BASE` and `COMPONENT` joined by one separator. If `COMPONENT` is absolute, the result is `COMPONENT`. | `('a','b')` → `'a/b'`; `('a/','b')` → `'a/b'`; `('a','/b')` → `'/b'` |
| `BASE_NAME(PATH)` | Final component | `'a/b.txt'` → `'b.txt'`; `'a/b/'` → `''` |
| `DIRECTORY_NAME(PATH)` | Everything before the final component | `'a/b.txt'` → `'a'`; `'b.txt'` → `''` |
| `FILE_EXTENSION(PATH)` | Extension of `BASE_NAME`, including the dot; `''` if none. A leading dot does not start an extension. | `'x.tar.gz'` → `'.gz'`; `'.bashrc'` → `''` |
| `STEM(PATH)` | `BASE_NAME` without its extension | `'a/x.tar.gz'` → `'x.tar'` |
| `NORMALIZE_PATH(PATH)` | Collapses repeated separators and resolves `.` and `..` lexically | `'a//b/./c/../d'` → `'a/b/d'` |
| `IS_ABSOLUTE_PATH(PATH)` | Default logical | `'/a'` → `.true.`; `'a'` → `.false.`; on Windows, `'C:\a'` → `.true.` |

#### `ABSOLUTE_PATH (PATH)`

- **Class:** Impure function.
- **Result:** `NORMALIZE_PATH(JOIN_PATH(cwd, PATH))`, where `cwd` is the
  current working directory. The path need not exist, and symbolic links are
  not resolved.

#### `CANONICAL_PATH (PATH, CANONICAL [, STAT, ERRMSG])`

- **Class:** Subroutine.
- **CANONICAL:** deferred-length allocatable character, `INTENT(OUT)`. Set to
  the absolute path of `PATH` with all symbolic links, `.` and `..` resolved.
- `PATH` must exist; otherwise an error occurs with `STAT_FS_NOT_FOUND`.

### 5.5 Tier 2 (extended)

#### Directory streams

```fortran
type :: directory_stream_type   ! opaque; finalization closes the stream
    private
    ...
end type

subroutine open_directory (stream, path [, stat, errmsg])
subroutine read_directory (stream, entry, end [, stat, errmsg])
    ! entry : type(directory_entry_type), intent(out)
    ! end   : logical, intent(out); .true. once there are no more entries
subroutine close_directory(stream [, stat, errmsg])
```

These provide lazy, constant-memory iteration over a directory, the equivalent
of `os.scandir`, for directories with very many entries. They also let a
program control its own recursion, for example to prune subtrees.

#### Links, temporary directories, timestamps, disk space

- **`MAKE_SYMLINK (TARGET, LINK [, STAT, ERRMSG])`** creates a symbolic link
  `LINK` pointing to `TARGET`. `TARGET` is stored as given and need not
  exist. On systems where creating links needs privileges (some Windows
  configurations), this gives `STAT_FS_PERMISSION` or `STAT_FS_UNSUPPORTED`.
- **`READ_SYMLINK (LINK, TARGET [, STAT, ERRMSG])`**: `TARGET` is
  deferred-length allocatable.
- **`MAKE_HARD_LINK (TARGET, LINK [, STAT, ERRMSG])`** creates a hard link.
- **`GET_TEMPORARY_DIRECTORY (PATH [, STAT, ERRMSG])`** returns a directory
  suitable for temporary files. It honours, for example, `TMPDIR` on POSIX
  and `GetTempPath` on Windows.
- **`MAKE_TEMPORARY_DIRECTORY (PATH [, PREFIX, STAT, ERRMSG])`** creates a
  new, uniquely named directory that only the current user can access, and
  returns its name in `PATH`. The caller is responsible for deleting it.
- **`SET_MODIFICATION_TIME (PATH [, TIME, STAT, ERRMSG])`** sets the
  modification time to `TIME` (`integer(int64)` nanoseconds since the epoch),
  or to the current time if `TIME` is absent, the equivalent of `touch`.
- **`GET_DISK_SPACE (PATH, TOTAL, FREE, AVAILABLE [, STAT, ERRMSG])`** reports
  the space on the filesystem holding `PATH`, as `integer(int64)` bytes.
  `AVAILABLE` is the space the calling user may use.

## 6. Examples

### 6.1 Create an output tree

```fortran
program setup_output
    use, intrinsic :: iso_fortran_filesystem
    implicit none
    integer :: istat
    character(:), allocatable :: msg

    call make_directory('results/run_001/plots', parents=.true., &
                        stat=istat, errmsg=msg)
    if (istat /= 0) error stop msg
end program
```

### 6.2 Process every `.dat` file in a directory

```fortran
use, intrinsic :: iso_fortran_filesystem
type(directory_entry_type), allocatable :: files(:)
integer :: i

call list_directory('data', files, pattern='*.dat')
do i = 1, size(files)
    if (files(i)%type == FILE_TYPE_REGULAR) call process(files(i)%path)
end do
```

### 6.3 Walk a tree and total the file sizes

```fortran
use, intrinsic :: iso_fortran_env, only: int64
use, intrinsic :: iso_fortran_filesystem
type(directory_entry_type), allocatable :: entries(:)
type(file_info_type) :: info
integer(int64) :: total
integer :: i

call list_directory('.', entries, recursive=.true.)
total = 0
do i = 1, size(entries)
    if (entries(i)%type /= FILE_TYPE_REGULAR) cycle
    call get_file_info(entries(i)%path, info)
    total = total + info%size
end do
print '(a,i0,a)', 'Total: ', total, ' bytes'
```

### 6.4 Only rebuild when the input is newer than the cache

```fortran
use, intrinsic :: iso_fortran_filesystem
type(file_info_type) :: src, dst
logical :: rebuild

call get_file_info('input.nml', src)
rebuild = .not. is_file('cache.bin')
if (.not. rebuild) then
    call get_file_info('cache.bin', dst)
    rebuild = src%modification_time > dst%modification_time
end if
if (rebuild) call regenerate_cache()
```

### 6.5 Safe atomic update of a file

```fortran
use, intrinsic :: iso_fortran_filesystem
integer :: u

open(newunit=u, file='state.dat.tmp', status='replace', action='write')
call write_state(u)
close(u)
call rename('state.dat.tmp', 'state.dat', overwrite=.true.)  ! readers never see a partial file
```

### 6.6 Work in a scratch directory, then clean up

```fortran
use, intrinsic :: iso_fortran_filesystem
character(:), allocatable :: home, tmp

call get_working_directory(home)
call get_temporary_directory(tmp)
tmp = join_path(tmp, 'mysolver_scratch')
call make_directory(tmp, parents=.true.)
call set_working_directory(tmp)
! ... run, writing files with relative names ...
call set_working_directory(home)
call delete_directory(tmp, recursive=.true.)
```

## 7. Alternatives considered

1. **Leave it to libraries (stdlib).** This is the status quo. It is
   discussed in [Section 4.3](#43-why-standardize-when-stdlib-exists): a
   library cannot integrate with unit connections or path interpretation, and
   it imposes C build requirements.
2. **Extend `INQUIRE` and `OPEN`/`CLOSE`.** For example, add
   `INQUIRE(FILE=f, TYPE=t)` or `INQUIRE(DIRECTORY=d, EXIST=e)`, as Intel
   already does as an extension. This fits existing syntax well for the
   inquiry cases, and is worth doing **in addition**. In particular, the
   standard should say what `INQUIRE(FILE=, EXIST=)` returns for a directory.
   But statements cannot express listing, renaming, or copying, which need
   procedures.
3. **New generic intrinsic procedures instead of a module.** This is possible,
   but it collides with vendor extension names (`RENAME`, `STAT`, `CHDIR`,
   `GETCWD`) and conflicts with the rule that standard intrinsic functions are
   pure. See [Section 3.1](#31-packaging-a-new-intrinsic-module).
4. **Standardize a C-interop binding to POSIX.** This is not portable to
   Windows, and it still leaves users handling `struct stat` and `dirent`.
5. **Only standardize `EXECUTE_COMMAND_LINE`-based idioms.** These depend on
   the shell, are slow, and are unsafe with untrusted names.

## 8. Open questions for the committee

1. **Module or intrinsic procedures?** The authors prefer an intrinsic module
   (Section 3.1). Is `ISO_FORTRAN_FILESYSTEM` an acceptable name?
2. **Impure functions.** `PATH_EXISTS`, `IS_DIRECTORY` and the other inquiry
   functions are impure. Is that acceptable for intrinsic module procedures,
   or must they be subroutines, as `DATE_AND_TIME` and `RANDOM_NUMBER` are?
   The authors think functions are essential for usability, as in
   `if (is_directory(d))`.
3. **Names.** Should the standard prefer `DELETE_*` (the vocabulary of `CLOSE`)
   or `REMOVE_*` (stdlib's `remove_directory`, Python's `os.remove`)? Is
   `RENAME` or `MOVE` the better name, given that it moves directories as
   well?
4. **Time representation.** Should times be integer nanoseconds since the
   epoch (as proposed), a `DATE_AND_TIME`-style `VALUES(8)` array, or both? Is
   a creation time ("birth time") wanted, even though it is not available
   everywhere?
5. **Trailing blanks and character kinds.** Is consistency with `FILE=`
   (trailing blanks ignored) the right choice? Should support for
   `ISO_10646` paths be required when that kind is supported?
6. **`LIST_DIRECTORY` ordering.** Should the standard require sorted output,
   or offer a `SORTED=` argument, at some cost to performance?
7. **Tier 2 scope.** Should directory streams be in the first paper, or
   should they follow once Tier 1 is accepted?
8. **Fixed-length outputs.** Should character outputs also accept
   fixed-length variables with a `LENGTH=` argument (the
   `GET_ENVIRONMENT_VARIABLE` style), or is deferred-length allocatable
   enough?

## 9. Implementation feasibility

- **POSIX:** `stat`/`lstat`, `mkdir`, `rmdir`, `unlink`, `rename`,
  `opendir`/`readdir`, `getcwd`/`chdir`, `realpath`, `symlink`/`readlink`,
  `fnmatch`, `statvfs`. Atomic no-overwrite rename uses `renameat2` (Linux)
  or `renamex_np` (macOS), falling back to a non-atomic check.
- **Windows:** `GetFileAttributesExW`, `CreateDirectoryW`,
  `RemoveDirectoryW`, `DeleteFileW`, `MoveFileExW`,
  `FindFirstFileW`/`FindNextFileW`, `Get`/`SetCurrentDirectoryW`,
  `GetFinalPathNameByHandleW`, `CreateSymbolicLinkW`, `CopyFileExW`,
  `GetDiskFreeSpaceExW`.
- **Existing portable implementations** to draw on:
  - C++17 `std::filesystem`, which covers essentially every Tier 1 and Tier 2
    item, and the Fortran wrappers built on it.
  - stdlib's `stdlib_system.c`.
  - The runtimes of gfortran and Intel Fortran, which already implement most
    of these as extensions.

## 10. References

1. j3-fortran/fortran_proposals issue #100, *File system and directory
   access*: <https://github.com/j3-fortran/fortran_proposals/issues/100>
2. Python `os` module: <https://docs.python.org/3/library/os.html>; also
   `os.path`, `shutil`, `pathlib`, `glob`, `tempfile`.
3. Fortran stdlib, `src/system/`:
   <https://github.com/fortran-lang/stdlib/tree/master/src/system> (commit
   `7aee522`), and the specification `doc/specs/stdlib_system.md`.
4. ISO/IEC 14882:2017 (C++17), clause [filesystems], `std::filesystem`.
5. Rust `std::fs` and `std::path`; Go `os` and `path/filepath`; Julia
   `Base.Filesystem`.
6. GNU Fortran intrinsic extensions (`CHDIR`, `GETCWD`, `RENAME`, `UNLINK`,
   `STAT`, `LSTAT`, `ACCESS`, `CHMOD`, `LINK`, `SYMLNK`).
7. Intel Fortran portability library `IFPORT` (`MAKEDIRQQ`, `DELDIRQQ`,
   `CHANGEDIRQQ`, `GETFILEINFOQQ`, `RENAMEFILEQQ`, `FULLPATHQQ`) and the
   `INQUIRE(DIRECTORY=)` extension.
