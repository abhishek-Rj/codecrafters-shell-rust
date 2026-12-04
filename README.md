# POSIX Shell in Rust

A POSIX-style command-line shell built from scratch in Rust as part of the [CodeCrafters "Build Your Own Shell" Challenge](https://app.codecrafters.io/courses/shell/overview).

The shell implements a custom REPL, a character-by-character state-machine tokenizer (handling single quotes, double quotes, and backslash escaping), a command lexer and parser/executor, built-in commands, `PATH`-based external program resolution, and stdout/stderr file redirection.

---

## Progress Tracker

| Feature / Stage | Status | Details |
| --- | :---: | --- |
| **REPL Loop** | ✅ Done | `$ ` prompt, stdout flushing, line reading, empty-line skipping, and `exit` handling (`src/shell/mod.rs`) |
| **Built-in Commands** | ✅ Done | `exit`, `echo`, `type`, `pwd`, and `cd` (`~`, `..`, `.`, and relative/absolute paths) |
| **External Program Resolution (`PATH`)** | ✅ Done | Scans `:`-separated `PATH` directories and checks Unix executable bits (`0o111`) |
| **External Command Execution** | ✅ Done | Spawns external binaries via `std::process::Command` and captures `stdout` & `stderr` |
| **Quoting & Backslash Tokenizer** | ✅ Done | Single quotes (`'...'`), double quotes (`"..."`), and backslash (`\`) escaping |
| **Output Redirection (Overwrite)** | ✅ Done | `>`, `1>` (stdout) and `2>` (stderr), with automatic parent directory creation |
| **Output Redirection (Append)** | ✅ Done | `>>`, `1>>` (stdout) and `2>>` (stderr) via `OpenOptions` append mode |
| **Modular Architecture Refactor** | ✅ Done | Split monolithic `src/main.rs` into `src/shell/{mod,command,executor,redirection}.rs` |
| **Pipelines (`\|`)** | 🚧 Planned | `"\|"` is listed in `OPERATOR_SYMBOLS`, execution wiring is not yet implemented |
| **Line Editing & Autocompletion** | 🚧 Planned | `rustyline = "18.0.0"` added to `Cargo.toml`, pending integration into `shell::run()` |
| **Persistent Command History** | 🚧 Planned | Planned alongside `rustyline` integration |

---

## Project Structure

```text
src/
├── main.rs                  # Entry point — delegates directly to shell::run()
└── shell/
    ├── mod.rs               # REPL loop, character-level tokenizer, and redirection dispatch
    ├── command.rs           # Core enums: BuiltInCommands, Commands, and CommandOutput
    ├── executor.rs          # Command lexer (classification/PATH lookup) and parser (execution)
    └── redirection.rs       # Operator detection (if_operator) and file write/append logic
```

---

## Deep Dive: How Everything Works

### 1. Entry Point & REPL Loop (`src/main.rs`, `src/shell/mod.rs`)

`main()` simply calls `shell::run()`, which enters an infinite REPL (`Read-Eval-Print Loop`):

1. **Prompt**: Prints `$ ` and immediately flushes `io::stdout()` so the prompt appears before waiting for input.
2. **Read**: Reads a line from `stdin` into a `String` buffer.
3. **Quick Guards**:
   - If `command.trim().is_empty()`, the iteration is skipped via `continue`.
   - If `command.trim() == "exit"`, the loop breaks and the shell terminates cleanly.
4. **Tokenize → Check Operators → Parse/Execute → Print or Redirect**: Passes the raw input string through the tokenizer, checks for redirection operators, invokes `parser()`, and routes `stdout`/`stderr` accordingly.

---

### 2. The Tokenizer: Quotes & Backslash Escaping (`src/shell/mod.rs`)

Before a command can be looked up or executed, the raw input line must be split into tokens (`Vec<String>`). Rather than doing a naive `.split_whitespace()`—which would break quoted strings with spaces or escaped characters—the shell scans `command.chars()` one character at a time using a 3-flag state machine:

```rust
let mut current: String = String::new();
let mut token: Vec<String> = Vec::new();
let mut is_single_quotes: bool = false;
let mut is_double_quotes: bool = false;
let mut is_backslash: bool = false;
```

Here is how each state flag controls every incoming character:

#### The Backslash (`\`)
The `is_backslash` flag acts as a one-character "escape mode" that forces the *next* character to be treated literally instead of as syntax:
- **Double backslash (`\\`)**: If `is_backslash` is already `true` when another `\` arrives, a single literal `\` is pushed into `current` and `is_backslash` is flipped back to `false`.
- **Inside single quotes (`'...'`)**: Single quotes preserve everything literally. When `is_single_quotes` is `true`, encountering `\` does **not** set `is_backslash`; the `\` is pushed directly into `current` as a normal character.
- **Unquoted or inside double quotes**: Sets `is_backslash = true` so the next character is escaped (for example, `\"`, `\'`, `\ `, or `\\`).
- **Any character following `\`**:
  - Escaped single quote (`\'`), escaped double quote (`\"`), or escaped space (`\ `): Pushed directly into `current` without toggling quotes or splitting the token, and `is_backslash` is reset to `false`.
  - Any other character (`_`): Pushed into `current`, and if `is_backslash` was `true`, it is reset to `false`.

#### Single Quotes (`'`)
- If `is_backslash` is `true`, `'` is treated as a literal character and `is_backslash` resets.
- If `is_double_quotes` is `true`, `'` is treated as a literal character (allowing inputs like `"it's working"`).
- Otherwise, `is_single_quotes` toggles (`!is_single_quotes`). Notice that the quote character itself is **not** pushed into `current`—this strips the outer delimiters while allowing adjacent segments like `'hello''world'` or `hello'world'` to concatenate into a single token (`helloworld`).

#### Double Quotes (`"`)
- If `is_backslash` is `true`, `"` is treated as a literal character and `is_backslash` resets.
- If `is_single_quotes` is `true`, `"` is treated as a literal character (allowing inputs like `'say "hi"'`).
- Otherwise, `is_double_quotes` toggles (`!is_double_quotes`), stripping the delimiter quotes.

#### Spaces (`' '`) & Token Boundaries
- **Unquoted & unescaped** (`!is_single_quotes && !is_double_quotes && !is_backslash`): A space marks the end of the current token. If `current` is non-empty, `std::mem::take(&mut current)` moves the accumulated string into `token` and leaves `current` empty—which automatically collapses multiple consecutive spaces into a single separator.
- **Escaped space** (`is_backslash == true`): Pushes a literal `' '` into `current` and resets `is_backslash`.
- **Quoted space** (`is_single_quotes` or `is_double_quotes`): Falls into the `_` arm and appends `' '` to `current` as part of the token.

#### End-of-Line Flush
Once all characters are processed, if `current` still holds characters, `current.trim_end().to_string()` is pushed into `token` (trimming the trailing `\n` from `stdin().read_line()`).

**Example trace:**
```text
Input:  echo "hello \"world\"" 'foo\bar' baz\ qux
Tokens: ["echo", "hello \"world\"", "foo\\bar", "baz qux"]
```

---

### 3. Command Data Model (`src/shell/command.rs`)

Three enums represent commands and their outputs across modules:

- **`BuiltInCommands`**: `Exit`, `Echo`, `Type`, `Pwd`, `CurrentDirectory`
- **`Commands`**:
  - `Builtin(BuiltInCommands)` — handled directly inside the shell process.
  - `External(String)` — holds the resolved absolute path of an external executable found in `PATH`.
- **`CommandOutput`**:
  - `Stdout(String)`
  - `Stderr(String)`

Separating output into `(Option<CommandOutput>, Option<CommandOutput>)` allows builtins and external commands to return `stdout` and `stderr` uniformly so the REPL can decide whether to print them to the terminal or route one of them to a file.

---

### 4. The Lexer (`lexer` in `src/shell/executor.rs`)

The `lexer(command: &str) -> Result<Commands, String>` function takes the first token (the command name) and classifies what kind of command it is:

1. **Built-in Matching**:
   First checks for exact matches against the shell's built-in keywords:
   - `"echo"` → `Commands::Builtin(BuiltInCommands::Echo)`
   - `"type"` → `Commands::Builtin(BuiltInCommands::Type)`
   - `"exit"` → `Commands::Builtin(BuiltInCommands::Exit)`
   - `"pwd"` → `Commands::Builtin(BuiltInCommands::Pwd)`
   - `"cd"` → `Commands::Builtin(BuiltInCommands::CurrentDirectory)`

2. **`PATH` Lookup & Executable Permission Check**:
   If the command is not a built-in, `lexer` reads `env::var("PATH")` and splits it on `":"` into a list of directories. For each directory, it constructs `{dir}/{command}` and calls `if_file_exist_and_executable(&path)`:
   - Checks `Path::new(path).is_file()` so directories with matching names are ignored.
   - Reads Unix file permissions via `std::os::unix::fs::PermissionsExt` and checks `metadata.permissions().mode() & 0o111 != 0` (verifying that at least one of owner/group/other execute bits is set).
   - Returns the first matching path immediately as `Ok(Commands::External(path))`.

3. **Unresolved Commands**:
   If `PATH` is missing or no executable file matches across any directory in `PATH`, `lexer` returns `Err("Coudn't parse the keyword".into())`.

---

### 5. The Parser & Execution Engine (`parser` in `src/shell/executor.rs`)

Once the command token is ready, `parser(command: &str, res_args: &[String]) -> (Option<CommandOutput>, Option<CommandOutput>)` calls `lexer(command)` and executes the matching behavior:

- **Unknown Command (`lexer` returns `Err`)**:
  Returns `(None, Some(CommandOutput::Stderr(format!("{command}: command not found\n"))))`.
- **`echo` (`BuiltInCommands::Echo`)**:
  Iterates over `res_args`, joins each argument with a single `' '`, appends `"\n"`, and returns it in `CommandOutput::Stdout`.
- **`type` (`BuiltInCommands::Type`)**:
  - Expects `res_args.len() == 1` (returns a `Stderr` error if more than one argument is passed).
  - Calls `lexer(res_args[0].as_str())` recursively:
    - If `Commands::Builtin(_)` → returns `"{arg} is a shell builtin\n"` on `Stdout`.
    - If `Commands::External(path)` → returns `"{arg} is {path}\n"` on `Stdout`.
    - If `Err` → returns `"{arg}: not found\n"` on `Stderr`.
- **`pwd` (`BuiltInCommands::Pwd`)**:
  Calls `env::current_dir()` and formats the current working directory path on `Stdout` (or returns the error on `Stderr`).
- **`cd` (`BuiltInCommands::CurrentDirectory`)**:
  Must run inside the shell process itself (not a child process) so directory changes persist across commands:
  - `~`: Reads `env::var("HOME")` and changes to the user's home directory.
  - `..`: Reads `env::current_dir()`, splits on `'/'`, drops the final segment, reconstructs the parent path, and changes into it.
  - `.`: Leaves the current directory unchanged.
  - Any other path: Passes it directly to `change_current_directory()`, which calls `env::set_current_dir` and prints `cd: {path}: No such file or directory` to `stderr` if it fails.
- **`exit` (`BuiltInCommands::Exit`)**:
  Returns `(None, None)` (actual exit is handled in the REPL loop).
- **External Programs (`Commands::External(_)`)**:
  Spawns the process via `std::process::Command::new(command).args(&res_args[..]).output()`, captures raw `stdout` and `stderr` bytes, converts them with `String::from_utf8_lossy`, and returns both wrapped in `(Some(CommandOutput::Stdout(...)), Some(CommandOutput::Stderr(...)))`.

---

### 6. Redirection & Operators (`src/shell/redirection.rs` & `src/shell/mod.rs`)

After tokenizing, `src/shell/mod.rs` calls `if_operator(&token[1..])` to check if any argument matches `OPERATOR_SYMBOLS`:

```rust
const OPERATOR_SYMBOLS: [&str; 7] = ["1>", ">", "2>", ">>", "1>>", "2>>", "|"];
```

When a redirection operator is found at `index_position`:
- **Command arguments**: `&token[1..=index_position]` are passed to `parser()`.
- **Target file arguments**: `next_args` (`&token[2 + index_position..]`) supplies the destination path (`&args[0]`).
- **Stream Routing**:
  - **Stdout operators (`>`, `1>`, `>>`, `1>>`)**: The `Stdout` buffer is passed to `operator()` to be written/appended to the file, while any non-empty `Stderr` is printed to the terminal with `eprint!`.
  - **Stderr operators (`2>`, `2>>`)**: The `Stderr` buffer is passed to `operator()` to be written/appended to the file, while any non-empty `Stdout` is printed to the terminal.
- **File Writing Modes in `operator()`**:
  - **Overwrite (`1>`, `>`, `2>`)**: Ensures the parent directory exists via `fs::create_dir_all(parent)` and writes the buffer with `fs::write(path, input)`.
  - **Append (`>>`, `1>>`, `2>>`)**: Opens the file using `fs::OpenOptions::new().append(true).create(true).open(path)` and appends the bytes via `file.write_all(input.as_bytes())`.

---

## Running Locally

### Prerequisites
- Rust / Cargo (`rust-version = "1.95"`, edition `2024`)

### Build & Run
```sh
./your_program.sh
```
Or directly with Cargo:
```sh
cargo run
```
