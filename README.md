# llmr

A tool to make any codebase LLM-ready. Scan directories, filter files using Unix-style glob patterns, and output contents with optional line numbers and report.

## Installation

```bash
cargo install --path .
```

## Usage

```bash
llmr [OPTIONS]
```

### Options

- `-r, --report`
  Outputs a summary report with the number of files analyzed, estimated tokens, and execution time.
- `-n, --line-numbers`
  Includes line numbers in each file's content output.

- `-s, --file-size <BYTES>`
  Maximum file size in bytes (default: 1MB). Skips files exceeding this size.

- `-t, --total-size <BYTES>`
  Maximum total size of all files in bytes (default: 100MB). Stops processing when reached.

- `-f, --num-files <NUMBER>`
  Maximum number of files to process (default: 10,000). Stops processing when reached.

- `-i, --include <PATTERNS>`
  Comma-separated Unix-style glob patterns to include files or directories.
  - Use `*.ext` for extensions (e.g., `*.rs`, `*.txt`).
  - Use `path/*` or `path/**` for directories (e.g., `src/*`, `tests/**`).
  - Use patterns like `*test*` or `main.rs` for file names.

- `-e, --exclude <PATTERNS>`
  Comma-separated Unix-style glob patterns to exclude files or directories.
  - Use `*.ext` for extensions (e.g., `*.bin`, `*.jpg`).
  - Use `path/*` or `path/**` for directories (e.g., `target/*`, `docs/**`).
  - Use patterns like `*test*` or `*.bak` for file names.

## Examples

1. **Include Specific Files**: Include only `main.rs` and `lib.rs` in any directory.
```bash
llmr -i "main.rs,lib.rs"
```

2. **Exclude Tests and Binaries**: Exclude files with `tests` in the name and `.bin` files.
```bash
llmr -e "*tests*,*.bin"
```

3. **Complex Filtering**: Include `.rs` files in `src/`, exclude `tests` files and `.o` files.
```bash
llmr -i "src/*.rs" -e "*tests*,*.o"
```

4. **Include Multiple Directories**: Include `.rs` files in `src/` and `tests/`.:
```bash
llmr -i "src/*.rs,tests/*.rs"
```

5. **Exclude Multiple Directories**: Exclude `target/` and `docs/` and their contents.
```bash
llmr -e "target/**,docs/**"
```

6. **Include All Source Files**: Include `.rs`, `.py`, and `.js` files in `src/` and `lib/`.
```bash
llmr -i "src/*.{rs,py,js},lib/*.{rs,py,js}"
```

## Notes

- Respects `.gitignore` files by default.
- Non-text files are included in the directory structure but marked as `[Non-text file]` and skipped for content output.
- Errors (e.g., file too large, read errors) are printed to stderr.
- Patterns follow Unix-style globbing: `*.rs` for extensions, `path/**` for recursive directories, `*test*` for file names.
- Exclude patterns take precedence over include patterns, following Unix conventions.
- Quote glob patterns in the shell to prevent expansion, especially if directories or files in the pattern do not exist.
