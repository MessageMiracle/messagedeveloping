# DALL — Requirements

## 1. Overview

DALL is the native command-line shell for DAOS, the DA Linux operating system. DAOS uses DAT as its terminal emulator.

DALL aims to provide a lightweight, fast, and practical shell for everyday command execution, interactive use, and scripting.

DALL uses familiar POSIX shell syntax and does not introduce a new shell language. POSIX shell behaviour is the foundation of the dialect. Selected Bash conveniences are supported only where they do not conflict with POSIX behaviour.

Instead of implementing every feature of Bash, DALL natively implements a practical subset of commonly used shell functionality. Advanced Bash-specific functionality is handled by delegating scripts to their requested interpreter.

DALL will eventually provide `/bin/sh` on DAOS. Until POSIX compatibility is reliable, DALL is installed separately and `/bin/sh` remains the system shell.

The primary goals are simplicity, efficiency, reliability, and compatibility with the existing Linux ecosystem.

**Status:** Initial requirements, under revision.

## 2. Design Principles

- Treat POSIX shell behaviour as the foundation; add Bash conveniences only where they do not conflict with POSIX behaviour.
- Keep native interpretation and external interpreter delegation clearly distinct, in behaviour and in documentation.
- Never silently change the meaning of a command or script, and never silently switch interpreters. Report unsupported syntax as an error.
- Parse an entire ordinary script before executing it, so static syntax errors are reported before side effects. Parse dynamically supplied code when it is encountered.
- Support UTF-8 and locale-aware character handling. Never crash on invalid UTF-8.
- Stay usable without writable persistent storage.
- Implement commonly used shell functionality natively, and delegate only functionality deliberately left out of the native implementation.
- Keep the implementation lightweight and efficient.
- Avoid unnecessary dependencies.
- Provide predictable behaviour and useful error messages.

## 3. Implementation

- Written in C11 or newer.
- Target Linux systems.
- Use standard Linux and POSIX interfaces wherever practical.
- Avoid unnecessary external libraries. Add a dependency only when the functionality cannot reasonably be implemented using standard facilities.
- Use process creation and execution mechanisms such as `fork()` and the `exec` family of functions for external programs.
- Keep lexical analysis, parsing, interpretation, and execution logically separated.
- Keep the native shell implementation independent of optional external interpreters. Delegation is a process-level action — executing another interpreter — never a linkage dependency.
- Build with GCC and Clang using a Make-based build system.
- Enable strict compiler warnings and keep the codebase clean under AddressSanitizer and UndefinedBehaviorSanitizer.
- Run continuous integration covering builds, tests, and sanitizer builds.
- Handle text as UTF-8 and respect the process locale through POSIX facilities.
- Require no setuid or setgid privileges and never run with unnecessary privileges.

## 4. Interactive Shell

DALL must provide a practical interactive command-line environment.

Requirements:

- Display a configurable command prompt. `PS1` sets the primary prompt and `PS2` the continuation prompt, which defaults to `> `. Both are plain strings customised through the environment or configuration. Bash-style prompt escapes such as `\u`, `\h`, and `\w` are not supported in v1.
- Read and process user input.
- Execute external commands.
- Support native built-in commands.
- Maintain the current working directory.
- Support in-memory command history for the current session only. DALL does not read or write a history file, does not support `HISTFILE`, and does not perform `!` history expansion.
- Support Emacs-style command-line editing, including cursor and word movement, deletion, and `Ctrl-R` incremental search over the current session's history. vi editing mode is not provided in v1.
- Support `Tab` completion from the names in the current directory, as described under Tab completion below.
- Keep line editing multibyte-safe: never split a valid UTF-8 character, and never crash on an invalid byte sequence.
- When standard input is not a terminal, run non-interactively: no prompt or line editing; commands are read from standard input and executed.
- Handle keyboard interrupts and terminal signals correctly. In interactive mode, `SIGINT` aborts the current input line or the running foreground command and returns to the prompt without terminating the shell.
- Restore terminal state after foreground commands exit, including when they are interrupted or terminate due to errors. Do not interfere with terminal features such as cursor movement, text selection, or keyboard input.
- Display useful error messages that identify the failing construct without unnecessarily exposing environment contents.
- Return appropriate exit statuses. External commands should preserve their exit statuses, while built-ins and shell operations should follow appropriate shell conventions.

### Tab completion

- `Tab` completes the word before the cursor from the entries in the current directory. Completion covers files and directories only; command names from `PATH`, option names, variable names and programmable completion are out of scope for v1.
- One match replaces the word and appends a space.
- Several matches extend the word to their longest common prefix and stop there, leaving the cursor after it.
- When the word cannot be extended, the matches are listed and the prompt, the line and the cursor position are redrawn unchanged.
- Names containing spaces, quotes or shell metacharacters are inserted quoted, so the completed word remains a single word.
- A leading `~` is expanded for matching and written back unexpanded.
- Completion never executes a command, never discards the line, and never moves the cursor off the edited line.
- Reverse completion and `Shift-Tab` cycling are not provided in v1.

## 5. Command Execution

DALL must support:

- Running external executables.
- Searching for executables through the `PATH` environment variable.
- Absolute and relative executable paths.
- Arguments containing spaces and special characters.
- Single and double quoted arguments.
- Environment variable expansion, with word splitting applied to unquoted expansions only.
- Pathname expansion (globbing), including `*`, `?`, and bracket expressions.
- Command exit-status handling, following the conventions below.
- Execution of common Linux command-line utilities.

External commands must execute as independent processes.

DALL must not unnecessarily reimplement existing Linux utilities. Commands such as `ls`, `mkdir`, `cat`, and `grep` must normally be executed as external programs.

### Exit status conventions

- A command that completes normally returns its own exit status.
- A command that cannot be found returns `127`.
- A command that is found but cannot be executed returns `126`.
- A command terminated by signal *n* is reported with status `128 + n`.
- A syntax error returns `2`.
- The shell's own exit status is that of the last command executed, or the value passed to `exit`.

### Execution fallback

If executing a file fails with `ENOEXEC`, DALL interprets that file as a shell script, provided it is suitable text input.

Permission errors and missing files never trigger this fallback. Binary files must never be interpreted as scripts. An empty text file is a valid empty script. DALL must protect against recursive interpreter fallback.

## 6. Built-in Commands

DALL must implement commonly used shell built-ins natively.

### Shell state and environment

- `cd` — Change the current working directory. With no argument, change to `HOME`. `cd -` returns to `OLDPWD`.
- `pwd` — Display the current working directory.
- `export` — Set or export environment variables. With no arguments, list exported variables.
- `unset` — Remove variables or functions.
- `set` — Set or unset shell options and positional parameters.
- `umask` — Set the file creation mask.
- `exec` — Replace the shell process with another program, or apply redirections without running a command.
- `command` — Execute a command while bypassing shell function lookup. Built-ins may still be executed.

### Input, output, and control

- `echo` — Display text.
- `read` — Read a line from standard input into variables.
- `exit` — Exit the shell with an optional status.
- `return` — Return from a function or sourced file.
- `shift` — Shift positional parameters.
- `local` — Declare variables local to a function. This is a supported Bash convenience.
- `trap` — Set signal and exit handlers.
- `.` and `source` — Execute commands from a file in the current shell environment. `source` is provided as a Bash-compatible alias for `.`.
- `eval` — Parse and execute arguments as shell code.
- `wait` — Wait for background processes and collect their exit statuses.
- `getopts` — Parse positional parameters as options, maintaining `OPTIND` and `OPTARG`.

### History, aliases, and help

- `alias` — Define command aliases.
- `history` — Display the current session's command history.
- `type` — Identify how a command will be interpreted: alias, function, built-in, or external.
- `help` — Display shell help.

### Loops and control flow

- `break` — Exit the innermost enclosing `for`, `while`, or `until` loop. An optional positive integer argument selects an outer loop level.
- `continue` — Skip the remainder of the current iteration and resume the next iteration of the innermost enclosing loop. An optional positive integer argument selects an outer loop level.
- `:` — Do nothing and return a successful status.

### Command resolution

Command resolution follows this order:

1. Alias expansion during command parsing.
2. Special built-in command lookup.
3. Shell function lookup.
4. Regular built-in command lookup.
5. External executable lookup through `PATH`.

Reserved words are handled by the shell parser rather than ordinary command lookup.

For v1, DALL treats the following commands as special built-ins: `:`, `.`, `break`, `continue`, `eval`, `exec`, `exit`, `export`, `return`, `set`, `shift`, `trap`, and `unset`.

`source` is a Bash-compatible alias for `.` and follows the same command-resolution rules. All other built-ins listed in this section are regular built-ins.

### Execution behaviour

Built-ins that modify shell state must execute inside the DALL process rather than in a separate child process.

Each element of a pipeline executes in a subshell environment. State changes inside a pipeline do not affect the parent shell.

`test`, `[`, and `printf` may be provided by external programs and do not need to be implemented natively.

### Out of scope for v1

Interactive job control is deferred: `jobs`, `fg`, `bg`, `Ctrl-Z` suspension, and stopped-job management.

Background execution, `$!`, `wait`, and child reaping remain in scope.

## 7. Shell Language and Syntax

DALL must use familiar POSIX shell syntax and must not introduce a new shell language.

The native implementation supports a practical subset of shell syntax rather than complete Bash compatibility. Unsupported syntax must be reported as an error. DALL must never guess at the meaning of a construct it does not implement.

### Lexical structure

- Command separation using newlines and semicolons.
- Comments beginning with `#` where `#` starts a word.
- Single quotes, double quotes, and backslash escaping.
- Line continuation using a trailing backslash.
- Blank lines and empty commands are ignored.
- Reserved words are recognised according to their syntactic context.

### Word expansion

Expansions are applied in the following order, as in POSIX:

1. Tilde expansion.
2. Parameter expansion: `$name`, `${name}`, `${name-word}`, `${name:-word}`, `${name=word}`, `${name:=word}`, `${name?word}`, `${name:?word}`, `${name+word}`, `${name:+word}`, `${name#pattern}`, `${name##pattern}`, `${name%pattern}`, `${name%%pattern}`, `${#name}`, and the special parameters `$?`, `$#`, `$@`, `$*`, `$$`, `$!`, `$0`, and `$1`–`$9`.
3. Command substitution using `$(...)` or legacy backtick substitution using `` `...` ``.
4. Arithmetic expansion using `$((...))`, as specified below.
5. Field splitting on `IFS`, applied only to unquoted expansion results.
6. Pathname expansion, applied only to unquoted expansion results, as described in §5.
7. Quote removal.

Double quotes suppress field splitting and pathname expansion while permitting parameter, command, and arithmetic expansion. Single quotes suppress all expansion.

`"$@"` expands to separate fields, preserving each positional parameter as a separate field. `"$*"` joins the positional parameters using the first character of `IFS`.

Backtick substitution behaves like `$(...)`, with the following differences:

- Within backtick substitution, a backslash retains its literal meaning except when followed by a backtick, backslash, or dollar sign. In those cases, it escapes the following character.
- Nested backtick substitutions require escaping the inner backticks.
- `$(...)` is preferred and supports nesting without this escaping requirement.

### Arithmetic expansion

`$((expression))` evaluates an integer expression and replaces it with its decimal result.

Supported operators, in decreasing precedence:

1. Unary `+`, `-`, and `!`.
2. `*`, `/`, and `%`.
3. `+` and `-`.
4. `<`, `<=`, `>`, and `>=`.
5. `==` and `!=`.
6. `&&`.
7. `||`.

Operators at the same precedence level are evaluated from left to right. Parentheses group subexpressions. The logical operators `&&` and `||` use short-circuit evaluation.

Operands may be signed decimal integers, octal integers with a leading `0`, hexadecimal integers with a leading `0x` or `0X`, or variable names. Variable values must contain a valid integer literal; they are not recursively evaluated as expressions.

An unset or empty variable evaluates to `0`. A variable containing an invalid integer value is an error.

Arithmetic uses signed 64-bit integers. Values outside the supported range, division or remainder by zero, and invalid expressions are errors. These errors must not crash the shell.

Assignment, comma, increment, decrement, bitwise, shift, and ternary operators are not supported and must produce a clear error.

### Redirection

- Input redirection `<`, output redirection `>`, and append redirection `>>`.
- Read-write redirection `<>`.
- Error redirection `2>` and combined redirection `2>&1` and `>&2`.
- Here-documents `<<` and `<<-`, including quoted delimiters that suppress expansion.
- File-descriptor duplication using `n>&m` and `n<&m`, and closing using `n>&-` and `n<&-`.
- Redirections may appear anywhere in a simple command, including a command that consists of
  redirections only. Such a command performs the redirections without executing another
  command; if all redirections succeed it returns status `0`. These redirections are
  temporary and are undone afterward. Use `exec` to make a redirection persist for the rest
  of the shell.

### Lists, grouping, and operators

- Pipes using `|`.
- Conditional execution using `&&` and `||`.
- Background execution using `&`.
- Subshells using `( ... )`.
- Command grouping using `{ ...; }`.
- Negation using `!`.

### Compound commands

- `if`, `then`, `elif`, `else`, `fi`.
- `for name in words; do ...; done`, and the form without `in`.
- `while ...; do ...; done` and `until ...; do ...; done`.
- `case word in pattern) ...;; esac`. Patterns use pattern-matching notation, in which `*` matches any string, including an empty string and `/`, `?` matches any single character, and bracket expressions match a set of characters. `|` separates alternative patterns within one arm, quoting a character removes its special meaning, the first matching arm is executed, and `*)` matches anything. There is no fallthrough between arms.
- Shell functions in POSIX form: `name() compound-command`.

### Assignments

- A variable assignment preceding a command applies only to that command's environment.
- A variable assignment without a command sets a shell variable in the current shell.
- `export` marks variables for export to child processes.

### Selected Bash conveniences

Supported because they do not conflict with POSIX behaviour:

- `source` as an alias for `.`.
- `local` inside functions.
- `$'...'` ANSI-C quoting.

### Deliberately not supported in v1

These must produce a clear error rather than being silently misinterpreted:

- `[[ ... ]]` conditional expressions.
- Arithmetic commands `(( ... ))`.
- Arrays and associative arrays.
- Process substitution `<(...)` and `>(...)`.
- Brace expansion `{a,b}` and `{1..5}`.
- `!` history expansion. This does not affect the supported `!` pipeline negation operator.

### Parsing guarantees

- The parser must correctly distinguish shell syntax from ordinary argument text.
- An entire ordinary script must be parsed before any of it is executed, so static syntax errors are reported before side effects. This includes checking the syntax of command substitutions.
- Dynamically supplied code, such as code passed to `eval` and sourced files, is parsed when encountered, before that code is executed.
- Syntax errors must identify the failing construct and its input position without exposing environment contents.

The implementation follows POSIX shell behaviour wherever practical.

## 8. Native Scripting

DALL must execute scripts with its native interpreter. The language is defined in §7; this section covers what is specific to running scripts.

### Script files

- A script is read from a file path given on the command line, from standard input when standard input is not a terminal, or from a command string supplied using `-c`.
- A leading `#!` line is a comment to the native interpreter. Interpreter selection is described in §10.
- Scripts are parsed in full before execution, as described in §7.
- A script that cannot be read, or that contains a syntax error, must fail with a clear message and a non-zero status before any command runs.

### Positional parameters

- `$0` is the shell name in interactive use, the script path when a script file is executed,
  and the `name` operand after `-c` when a command string is used. `$1`–`$9` are the first
  nine arguments, and `shift` moves them.
- `"$@"` expands to the individual arguments; `"$*"` joins them with the first `IFS` character.
- `$#` is the argument count.
- Function calls temporarily replace the positional parameters with the function's arguments. The previous positional parameters are restored when the function returns.

### Functions

- Functions are defined in POSIX form and are called like commands.
- `local` creates variables scoped to the function.
- `return` exits the function with an optional status, which becomes the function's status.
- Inside a function, the positional parameters are the function's arguments, not the script's.
- Positional parameters are restored when a function returns, including after nested function calls.
- Recursion is permitted.

### Error handling

- The exit status of the last command is available as `$?`.
- `trap` handles signals and the `EXIT` condition.
- `set -e` causes the shell to exit when a command fails, following the documented POSIX rules and exceptions.
- Without `set -e`, a failing command does not stop the script; the script decides through explicit status checks.
- Shell-level failures — syntax errors, unreadable files, failed redirections, failed `cd` — must produce a message on standard error and a non-zero status. Unless `set -e` or another explicit control-flow rule applies, these failures do not automatically terminate the script.

### Variables and environment

- Variables assigned in a script are shell variables unless exported.
- The inherited environment is available as shell variables.
- `export` and `unset` behave as described in §6.
- Command substitution strips trailing newlines from the result.

### Command-line invocation

- `dall` — interactive when standard input is a terminal; otherwise read commands from
  standard input.
- `dall -c command [name [argument ...]]` — execute the command string, then exit. If a
  `name` operand follows the command string it becomes `$0`; the remaining operands become
  the positional parameters.
- `dall script [argument ...]` — execute the named script.
- `dall -i` — force interactive mode.
- `dall -s` — read commands from standard input.
- `dall --norc` — Do not read any configuration file, including `/etc/dallrc`.
- `dall --rcfile file` — Read `file` instead of the default user configuration file.

### Quoting

Quoting, escaping, and expansion follow §7 exactly. Scripts and interactive input share one grammar and must not diverge.

DALL prioritises common scripting patterns and practical compatibility over implementing every feature of existing shells.

## 9. Bash and POSIX Compatibility

Compatibility with existing shell scripts is an important project goal.

### POSIX-oriented compatibility

POSIX shell behaviour is the dialect foundation. DALL must support commonly used POSIX shell syntax and semantics natively, within the features listed in §7.

The objective is to run ordinary POSIX-oriented scripts natively, without delegation.

### Selected Bash conveniences

DALL implements a small number of Bash conveniences that improve everyday use and do not conflict with POSIX behaviour. The current set is listed in §6 and §7: `source`, `local`, and `$'...'` quoting.

Where POSIX behaviour and a Bash convenience disagree, POSIX behaviour takes precedence.

### Advanced Bash compatibility

DALL is not a complete Bash replacement. Advanced Bash-specific features are handled by external Bash execution and are not implemented natively.

Examples:

- Arrays and associative arrays.
- Bash-specific parameter expansion beyond the POSIX set.
- Process substitution.
- Bash-specific shell options.
- Interactive job control and stopped-job management.
- `[[ ... ]]`, arithmetic commands `(( ... ))`, `select`, `function` keyword definitions, and brace expansion.
- Other unsupported Bash-specific syntax.

POSIX arithmetic expansion `$((...))` remains supported as specified in §7. It is distinct from the unsupported Bash-style arithmetic command `((...))`.

When unsupported syntax appears in a natively interpreted script, DALL must report an error rather than guess at its meaning.

### Distinguishing native from delegated execution

Native interpretation and delegated execution are separate paths:

- **Native:** DALL reads, parses, and executes the script itself. Supported syntax runs; unsupported syntax is an error.
- **Delegated:** DALL executes another interpreter as a child process and hands it the script. DALL does not parse the script in that case.

The two paths must be distinguishable by the user, both in behaviour and in error messages. DALL must never move from one path to the other partway through a script.

## 10. External Interpreter Delegation

DALL must support executing scripts through external interpreters.

Examples:

- `#!/bin/sh` — Use the interpreter specified by `/bin/sh`. On DAOS this will eventually be DALL itself; until then it remains the system shell.
- `#!/bin/bash` — Use Bash.
- `#!/usr/bin/env bash` — Use `/usr/bin/env` to resolve Bash through `PATH`.
- `bash script.sh` — Run the script explicitly through Bash, without DALL parsing.

Bash must remain an optional dependency. Normal DALL operation must not require Bash.

### Interpreter selection

When DALL is asked to execute a script file, the interpreter is chosen in this order:

1. An explicit interpreter invocation takes precedence. For example, `bash script.sh` is handled by Bash, and the script's shebang is not used for interpreter selection.
2. Otherwise, use the interpreter named by the script's shebang. If the shebang names DALL, interpret the script natively rather than executing DALL again as a child process.
3. If there is no shebang, interpret the script natively.

A shebang names the interpreter; it does not give DALL permission to substitute a different one. If the named interpreter is unavailable, DALL reports a clear error and does not fall back to another interpreter.

Arguments specified after the interpreter name on the shebang line must be passed to that interpreter according to the system's shebang conventions.

### Delegation rules

- Do not assume a script is compatible with DALL merely because it looks simple.
- Do not switch interpreters partway through script execution. The decision is made once, before the script runs.
- If DALL encounters unsupported syntax in a natively interpreted script, report the error. DALL never silently switches to Bash.
- Preserve the script's arguments, environment, working directory, and standard input, output, and error streams when delegating.

### Scope of DALL's parsing

- A delegated script is not parsed by DALL; its syntax is the interpreter's responsibility.
- A natively interpreted script is parsed in full before execution, as described in §7, so unsupported syntax is reported before any command runs.
- When DALL selects itself as the interpreter, the leading shebang line is treated as a comment and ignored by the native parser.
- Code produced at runtime by `eval`, command substitution, or a sourced file is parsed when it is encountered, as described in §7.

## 11. Process Management

DALL must support basic process management.

### Process creation and reaping

- Launch external processes using `fork()` and the `exec` family of functions.
- Wait for foreground processes to complete before continuing.
- Retrieve and preserve exit statuses, following the conventions in §5.
- Reap every child process and avoid zombie processes, including children started in the background.
- Handle interrupted system calls (`EINTR`) appropriately.

### Pipelines

- Connect pipeline stages using pipes.
- Start all pipeline stages before waiting for them, so they can execute concurrently.
- Close unused pipe descriptors in each process.
- The exit status of a pipeline is the status of its last stage.

### Background processes

- Start background commands using `&` without waiting for them to finish.
- Record the process ID of the most recent background command in `$!`.
- Provide the `wait` built-in to wait for background processes and collect their exit statuses.
- Report background process completion when running interactively.
- Background commands must not read from the terminal through standard input by default. Unless
  explicitly redirected, their standard input must behave as if connected to `/dev/null`.
- Reap completed background processes even when the user does not explicitly call `wait`.
- When DALL exits, it does not wait for background jobs and does not send them signals. They
  continue running and are reparented by the system. Their standard input is already
  disconnected as described above; standard output and standard error remain connected to the
  terminal unless they were redirected.

### Foreground process groups

- Place each foreground job in its own process group.
- Give the foreground process group control of the terminal before execution.
- Return terminal control to DALL when the foreground job finishes, is interrupted, or fails to start.
- Restore terminal state after foreground execution.
- Ensure terminal-generated signals, such as `SIGINT`, reach the foreground process group.

### Not in v1

Full interactive job control is deferred. This includes:

- `jobs`
- `fg`
- `bg`
- `Ctrl-Z` suspension
- Stopped-job management

Basic background execution, `$!`, `wait`, process groups, and child reaping remain in scope.

## 12. Input and Output

DALL must support standard input, standard output, and standard error, along with shell-style redirection and pipelines.

### Redirection

Redirection syntax is defined in §7. This section defines how redirections behave.

- Redirections are applied from left to right, so `>file 2>&1` and `2>&1 >file` produce different results.
- Read-write redirection `<>` opens a file for both reading and writing without truncating it. The default file descriptor is standard input.
- Descriptor duplication copies the referenced open file description at the moment the redirection is applied.
- Redirections applied to built-ins or other commands executed inside DALL must be undone after the command completes. They must not permanently alter the shell's own file descriptors.
- Redirections applied to external commands affect the child process and do not alter the shell's own file descriptors.
- A redirection that cannot be applied must fail the command with a non-zero status, and the command itself must not run.
- Here-document expansion and delimiter rules follow §7.

### Pipes

- Connect commands using `|`, with all pipeline stages running concurrently.
- Pipeline stages run in subshell environments, as described in §6.
- Each stage receives the appropriate pipe as its standard input or standard output.
- Unused pipe descriptors must be closed so that data flows correctly and end-of-file is delivered when appropriate.
- Explicit redirections on a pipeline stage must be applied according to the normal left-to-right redirection rules.

### File descriptors

- Children must receive the file descriptors required by the command. Descriptors used internally by DALL must not leak into child processes.
- The shell must close its own copies of pipe and redirection descriptors when they are no longer needed.
- Standard input, standard output, and standard error are inherited from the shell when they are not redirected.
- File descriptors must be managed carefully to avoid leaks and unintended access to pipes or files.

### Terminal interaction

- External applications must be able to interact with the terminal normally, including reading input, querying terminal dimensions, and controlling terminal settings.
- Before running a foreground command, DALL must restore the terminal settings that existed before its line editing began.
- DALL must not leave the terminal in a mode that interferes with a foreground application.
- After a foreground command finishes, DALL must restore its own interactive line-editing mode before displaying the next prompt.
- Terminal settings must be restored correctly even when a foreground command is interrupted or terminates due to an error.

## 13. Environment

DALL must manage shell variables and process environments correctly.

### Environment inheritance and variables

- Inherit the environment of the parent process at startup.
- Keep shell variables and exported variables distinct. Variables remain available inside DALL, while only exported variables are passed to child processes.
- `export` marks a variable for export; it does not remove the variable from the shell's own variable table.
- `unset` removes variables and their export attributes.
- Pass the appropriate environment to child processes, including per-command variable assignments.
- Do not expose DALL-internal state through child-process environments unless explicitly exported by the user.
- Pass inherited variables such as `TERM` to child processes unchanged. DALL does
  not set or override `TERM`.

### Command lookup

- Support `PATH` lookup for external commands.
- Follow POSIX rules for an unset or empty `PATH`.
- An empty component in `PATH` represents the current working directory.
- Define a predictable default search path when `PATH` is unset.

### Standard variables

DALL must handle the following variables consistently:

- `HOME` — Used by `cd` with no arguments and by tilde expansion. Do not invent a value if the user's home directory cannot be determined.
- `PATH` — Used to locate external commands. Use a documented default when it is absent.
- `IFS` — Defaults to space, tab, and newline when not otherwise set.
- `PWD` — Represents the current working directory and must remain consistent with `cd`.
- `OLDPWD` — Represents the previous working directory and must be updated by `cd`.
- `PPID` — The process ID of DALL's parent process, set when DALL starts. DALL does not update
  it if the parent process changes.
- `OPTIND` — Index of the next positional parameter to process with `getopts`. Initialised to `1`.
- `OPTARG` — The argument of the option most recently processed by `getopts`.

### Working directory

- Maintain the current working directory correctly.
- Keep `PWD` and `OLDPWD` consistent when `cd` succeeds.
- Failed directory changes must not leave these variables inconsistent with the actual working directory.

### Startup configuration

- Support environment and variable configuration during shell startup, as described in §15.
- Apply startup configuration without requiring writable persistent storage.

## 14. Terminal and Signal Handling

DALL must work correctly inside DAT and other compatible terminal emulators.

### Terminal handling

- Read input from the terminal and write output to it normally.
- Preserve standard terminal input and output behaviour.
- Enter raw or non-canonical terminal mode only while reading an interactive command line.
- Restore the previous terminal settings after line input, including on errors and when interrupted.
- Before launching a foreground application, restore the terminal settings that existed before DALL began line editing. Restore DALL's interactive settings when control returns.
- Do not interfere with terminal features such as cursor movement, text selection, and keyboard input.
- Handle terminal resizing safely, updating the dimensions used by line editing without corrupting its state.
- Detect when standard input is not a terminal and avoid interactive terminal operations in that case.

### Signals

- `SIGINT` aborts the current input line or interrupts the running foreground command in interactive mode without terminating DALL. In non-interactive mode, signal handling follows POSIX shell behaviour.
- `SIGQUIT` must not terminate an interactive DALL shell. Foreground child processes must receive the appropriate signal disposition.
- `SIGTERM` terminates DALL cleanly, restoring terminal settings and releasing resources.
- `SIGCHLD` is used to detect child-process state changes and reap completed children without losing exit statuses or disturbing foreground process waiting.
- `SIGWINCH` updates the terminal dimensions used by line editing.
- `SIGTSTP`, `SIGTTIN`, and `SIGTTOU` must not unexpectedly stop DALL while it owns the terminal.
- Signal handlers must use only async-signal-safe operations. More complex signal processing must be deferred to the main execution loop or another safe mechanism.
- Child processes must receive appropriate signal dispositions. Signals ignored by the parent before DALL started must retain the inheritance behaviour required by POSIX. Signal handlers and dispositions installed by DALL for its own operation must not unintentionally interfere with child processes.
- Restore the appropriate signal mask and dispositions in child processes before executing external programs.
- Signals intended for a foreground job must reach its process group, not an unrelated process group or DALL itself.

### Terminal contract

DALL relies on the terminal emulator for these, and must not require more:

- A POSIX pseudoterminal carrying standard input, output, and error.
- The window size reported through the PTY, and `SIGWINCH` when it changes.
- No shell integration sequences. DALL works with the standard terminal
  interface alone, so DAT and any compatible emulator behave the same.

### Cleanup and recovery

- Restore terminal settings whenever DALL exits, including during error handling and signal-driven termination.
- Ensure interrupted system calls and signal delivery do not leave terminal state, child-process tracking, or internal resources inconsistent.
- DALL must remain usable after a foreground process is interrupted or terminates unexpectedly.

## 15. Startup and Configuration

DALL supports optional configuration files and startup settings. Configuration is never required: DALL must start and work correctly when no configuration files are present.

### Configuration files

- `/etc/dallrc` — optional system-wide configuration, read first.
- `~/.dallrc` — optional per-user configuration, read after the system-wide file.
- `DALLRC` — when set, specifies the user configuration file instead of `~/.dallrc`.
- `--rcfile file` — specifies the user configuration file instead of the default user configuration file or the file named by `DALLRC`.
- `--norc` — skips all configuration files, including `/etc/dallrc`.

Configuration loading rules:

- Interactive shells read configuration by default.
- Non-interactive shells do not read configuration by default. They read it only when `DALLRC`, `--rcfile`, or another explicit configuration request is provided.
- The system-wide configuration is read before the user configuration.
- `DALLRC` and `--rcfile` replace only the user configuration file; they do not replace `/etc/dallrc`.
- `--norc` takes precedence over other configuration options and skips all configuration files.
- Configuration files are parsed and executed as shell code using the same grammar as §7.
- Each configuration file must be parsed before its commands are executed. A syntax error must prevent that file from executing.

### Capabilities

Configuration files may define:

- The prompt, through `PS1` and `PS2`.
- Environment and shell variables.
- Aliases.
- Shell behaviour settings controlled by the `set` built-in.
- Startup commands.

### Shell options

The `set` built-in controls the following options in v1:

- `-e` — exit when a command fails, following the documented POSIX rules and exceptions.
- `-u` — treat expansion of an unset variable as an error.
- `-x` — print commands to standard error as they are executed.
- `-f` — disable pathname expansion.

Each option can be enabled with `set -x` and disabled with `set +x`, using the corresponding option letter.

`$-` reports the options currently in effect.

Unsupported options must produce a clear error rather than being silently ignored.

### Requirements

- Configuration must not require writable persistent storage.
- Missing configuration files are not an error.
- An unreadable or invalid configuration file must produce a message on standard error. DALL must skip that file and continue startup rather than refusing to start.
- Configuration files execute with the same permissions as DALL. They must never be read or executed with elevated privileges.
- Configuration settings must be inspectable through the appropriate built-ins, including `set`, `alias`, and `type`.
- DALL must not run with setuid or setgid privileges.

## 16. Performance and Reliability

### Performance

- Keep startup time low.
- Minimize memory usage.
- Avoid unnecessary process creation.
- Avoid unnecessary system calls.
- Avoid unnecessary copies of command strings and expansion results.
- Memory use must stay proportional to the size of the data being processed. Resources used by
  a completed command must be released, so a long interactive session does not grow without
  bound.
- Assess performance using the benchmarks described in §17 rather than fixed thresholds.
- Record hardware, compiler, and system information with every benchmark result.

### Reliability

- Handle invalid input without crashing, including invalid UTF-8, malformed syntax, and truncated here-documents.
- Handle failed command execution gracefully, with a useful message on standard error and a non-zero status.
- Release allocated resources correctly.
- Avoid file descriptor leaks.
- Handle interrupted system calls appropriately.
- Handle allocation failure by reporting an error and stopping the affected operation safely rather than continuing with corrupted state.
- Ensure that a failed command does not leave DALL's internal state corrupted.
- Remain usable after any command fails, is interrupted, or is terminated by a signal.
- Preserve terminal settings, working directory state, and child-process tracking correctly during error recovery.

## 17. Compatibility and Testing

DALL must be tested against common Linux command-line programs, shell scripts, and interactive workflows.

### Tooling

- Build and test with both GCC and Clang.
- Keep the codebase clean under strict compiler warnings.
- Run the test suite under AddressSanitizer and UndefinedBehaviorSanitizer.
- Run the test suite through continuous integration for every change.
- Maintain automated regression tests for bugs discovered during development.

### Functional coverage

Tests must cover:

- Lexical structure: quoting, escaping, line continuation, comments, and reserved words.
- Word expansion: tilde, parameter, command substitution, arithmetic expansion, field splitting, pathname expansion, and quote removal.
- Redirection, here-documents, file-descriptor handling, and pipelines.
- Built-ins, including their failure modes and exit statuses.
- Conditional statements, loops, functions, and `case`.
- Variables, assignments, `export`, and `unset`.
- Positional parameters and script arguments.
- `getopts`, including option grouping, option arguments, and the `OPTIND` reset idiom.
- Exit statuses, including `127`, `126`, `128 + n`, and syntax errors.
- Shell options: `set -e`, `set -u`, `set -x`, and `set -f`.
- `trap` and signal handling.
- Foreground and background execution, `$!`, `wait`, and child-process reaping.
- Interactive line editing, `Ctrl-R` search, history, and prompt handling.
- Non-interactive execution when standard input is not a terminal.
- Invalid UTF-8 and multibyte character editing.
- Configuration handling, including missing, unreadable, and invalid files.
- Interpreter selection, shebang handling, and `ENOEXEC` fallback.
- Error messages that identify the failing construct without unnecessarily exposing environment contents.
- Interactions between features, including quoting with expansions, pipelines with redirections, and functions with positional parameters.

### Compatibility testing

- An interactive session inside DAT, the DAOS terminal emulator.
- Simple POSIX-oriented scripts.
- Scripts using the supported Bash conveniences.
- Advanced Bash scripts executed through external interpreter delegation.
- Interactive applications such as `vim`, `less`, and `htop`.
- Programs that require normal terminal input and output.
- Foreground applications that change terminal settings and restore them on exit.
- Background processes and pipelines that terminate normally or receive signals.
- Differential testing against a reference POSIX shell wherever practical.

For differential testing, compare output, exit status, and observable behaviour for scripts that use features supported by both shells. Differences must be investigated and documented. Differences caused by intentionally unsupported features or documented implementation choices are not automatically failures. Documented deviations, including non-recursive arithmetic operands and out-of-range arithmetic being an error, are expected differences.

Interactive behaviour must be tested using a pseudo-terminal (PTY), not only through ordinary input and output redirection.

### Benchmarks

Benchmarks must measure and record:

- Shell startup time.
- Command parsing time.
- Simple command execution overhead.
- Pipeline overhead.
- Memory usage.

Each benchmark result must record:

- Hardware information.
- Compiler and compiler version.
- Build flags.
- Kernel version.
- Relevant system information.

No fixed performance pass or fail thresholds are defined at this stage.

## 18. Project Goals

DALL is a lightweight native shell for DAOS, not an attempt to create a complete Bash replacement.

Its primary goals are:

1. Provide a native command-line shell for DAOS.
2. Use familiar POSIX shell syntax rather than introducing a new language.
3. Implement commonly used shell functionality natively.
4. Support practical everyday command execution and scripting.
5. Prioritise POSIX-oriented compatibility.
6. Support selected Bash conveniences where appropriate.
7. Delegate scripts to their requested interpreters when native interpretation is not intended.
8. Run existing Linux command-line programs normally.
9. Maintain a lightweight, reliable, portable, and understandable implementation.

DALL is explicitly not:

- A complete Bash replacement.
- A shell that guesses at the meaning of unsupported syntax.
- A component of the DAOS authentication or cloud architecture.
- A terminal emulator or replacement for DAT.
- A provider of full interactive job control in v1.

DALL must remain a standalone Linux shell. Its normal operation must not depend on DAOS-specific services or infrastructure.

The final result should feel familiar to users of existing Linux shells while remaining simple, efficient, and practical.

## 19. Security

DALL executes arbitrary commands and scripts. Its security requirements focus on safe resource management, predictable execution, and avoiding unnecessary privileges.

- DALL must not run with unnecessary elevated privileges and must not require setuid or setgid execution.
- Environment variables and shell expansions must be handled safely. Do not use fixed-size buffers for variable-length input, silently truncate data, or evaluate ordinary data as code.
- File descriptors and child processes must be managed correctly, without leaks or unintended inheritance.
- Signals must be handled correctly, using only async-signal-safe operations inside signal handlers.
- Configuration files must be treated as executable input. DALL must never execute them with elevated privileges or assume that their contents are trustworthy.
- Configuration files must execute with the same privileges as the running DALL process.
- Child processes receive the inherited environment and exported shell variables, together with any applicable per-command assignments. Unexported shell variables and DALL-internal state must not be exposed.
- External commands and scripts must not be assumed trustworthy. DALL must not silently elevate their privileges or bypass normal operating-system permission checks.
- Error messages and execution traces must not unnecessarily expose environment contents, credentials, or other potentially sensitive data.
- DALL must not introduce unnecessary privilege escalation, unsafe temporary files, or insecure resource handling.
- DALL implements no authentication, token management, cloud integration, or relationship
  with the DAOS daemon (`dadaemon`). Private tokens are never passed to, stored by, or
  forwarded by DALL, and DALL must not read or cache credentials belonging to DAOS services.
  
## 20. Out of Scope for v1

The initial version does not include:

- Tab completion.
- `!` history expansion.
- Persistent command history (`HISTFILE`).
- vi editing mode.
- Bash-style prompt escapes such as `\u`, `\h`, and `\w`.
- Full interactive job control: `jobs`, `fg`, `bg`, and `Ctrl-Z` suspension.
- `[[ ... ]]`, arithmetic commands `(( ... ))`, `select`, and `function` keyword definitions.
- Arrays and associative arrays.
- Process substitution `<(...)` and `>(...)`.
- Brace expansion `{a,b}` and `{1..5}`.
- `+=` assignment.
- Login-shell startup duties, including `/etc/profile` and `~/.profile`.
- Automatic management of background jobs through login-shell or session-specific `SIGHUP` cleanup policies.
- Bash, zsh, or fish compatibility modes.
- A plugin system, built-in editor, file manager, or graphical configuration interface.
- `readonly` and read-only variable semantics.

These limitations apply to DALL's native implementation. Scripts that explicitly request another available interpreter may still use that interpreter's features through delegation, as described in §10.

## 21. Acceptance Criteria

The initial implementation is successful when:

1. DALL builds without warnings under GCC and Clang, and the test suite passes under AddressSanitizer and UndefinedBehaviorSanitizer.
2. DALL starts interactively, displays a prompt, executes a command, and returns its exit status.
3. Quoting, escaping, and all supported expansions in §7 behave as specified, including field splitting and pathname expansion.
4. `$@`, `$*`, `$#`, `$?`, `$$`, and `$!` expand correctly.
5. Redirection, append redirection, here-documents, descriptor duplication, error and combined redirection, and pipelines work correctly.
6. Every built-in specified for v1 in §6 works, including its failure modes and exit statuses.
7. `if`, `for`, `while`, `until`, `case`, and shell functions work, including `local` and `return`.
8. Positional parameters are correct in scripts and functions and are restored correctly when functions return.
9. `set -e`, `set -u`, `set -x`, and `set -f` behave as specified, and `$-` reports the active options.
10. `trap` handles supported signals and the `EXIT` condition correctly.
11. Exit statuses follow §5, including `127`, `126`, `128 + n`, and `2`.
12. Background execution with `&` works, `$!` is set correctly, `wait` returns the appropriate status, and completed children are reaped without leaving zombies.
13. Foreground commands and pipelines receive terminal signals correctly, and DALL survives `Ctrl-C`.
14. Interactive editing supports the documented Emacs-style keys and `Ctrl-R` search, without splitting valid multibyte characters.
15. Command history is available within the current session, and DALL does not create or use a persistent history file.
16. `PS1` and `PS2` are configurable, and `PS2` defaults to `> `.
17. Non-interactive execution from standard input or `-c` displays no interactive prompt.
18. `/etc/dallrc`, `~/.dallrc`, `DALLRC`, `--rcfile`, and `--norc` behave as specified. Missing, unreadable, or invalid configuration files do not prevent DALL from starting.
19. Shebang handling, explicit interpreter invocation, and delegation preserve script arguments, environment, working directory, and standard input, output, and error streams.
20. Unsupported syntax in a natively interpreted script produces a clear error. DALL never silently switches to Bash or another interpreter.
21. A script containing a static syntax error performs no commands or side effects before failing.
22. `ENOEXEC` fallback executes a suitable shebang-less text script and never interprets a binary file as a script.
23. Interactive applications such as `vim`, `less`, and `htop` work normally.
24. Scripts using the supported POSIX-oriented features produce the same output and exit status as a reference POSIX shell, wherever practical. Differences must be investigated and documented.
25. Invalid UTF-8 input never crashes the shell.
26. A long test session leaves no leaked file descriptors or unreaped child processes.
27. Benchmarks for startup, parsing, execution, pipelines, and memory usage are recorded with hardware and toolchain information.
28. DALL runs an interactive session inside DAT with line editing, window resizing,
    and foreground applications working correctly.

## 22. Glossary

- **DAOS** — The DA Linux operating system for which DALL is the native shell.
- **DAT** — The DAOS terminal emulator in which DALL is intended to run.
- **DALL** — The native command-line shell described by this document.
- **POSIX shell** — The shell language and behaviour defined by POSIX, used as DALL's dialect foundation.
- **Native interpretation** — DALL reads, parses, and executes a script itself.
- **Delegation** — DALL executes another interpreter as a child process and hands it the script.
- **Built-in** — A command implemented inside DALL rather than as an external program.
- **External command** — An executable program launched by DALL as a separate process.
- **Job** — A process or pipeline managed by the shell, whether running in the foreground or background.
- **Pipeline** — A sequence of commands connected by pipes, where the output of one command becomes the input of the next.
- **Process group** — A group of related processes managed together, particularly for foreground terminal signal delivery.
- **Redirection** — Changing where a command receives input or sends output by modifying its file descriptors.
- **File descriptor** — An integer identifier used by a process to access an open file, pipe, terminal, or other input/output resource.
- **Environment** — A collection of exported variables passed from a process to its child processes.
- **Shell variable** — A variable maintained inside DALL. It is passed to child processes only when exported.
- **Word expansion** — The transformations applied to shell words before a command executes, including parameter expansion, command substitution, field splitting, and pathname expansion.
- **Here-document** — A shell construct that supplies a block of input text to a command.
- **PTY (pseudo-terminal)** — A software interface that provides terminal-like input and output for interactive programs and automated terminal testing.
- **Shebang** — The `#!` line at the beginning of an executable script that identifies its requested interpreter.


