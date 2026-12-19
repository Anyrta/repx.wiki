# repx — Usage Guide (v2.0.0)

Welcome to the official **repx** Wiki. This guide covers installation, common workflows, flag execution order, real-world pipelines, and troubleshooting for **repx v2.0.0** (Go rewrite).

> **Design note:** `repx` separates data from status logs. Transformed lines always go to `stdout`, while banners and status messages (`[INF]`, `[OK]`, `[WRN]`, `[ERR]`, `[DBG]`) go to `stderr`. This makes it safe to use inside Unix pipelines.

---

## Table of Contents

1. [Installation](#installation)
2. [Basic Syntax](#basic-syntax)
3. [Execution Order](#execution-order)
4. [Real-World Recipes](#real-world-recipes)
   - [Find, Replace & Delete](#find-replace--delete)
   - [Line Templating (`-t`)](#line-templating--t)
   - [Filtering & Deduplication](#filtering--deduplication)
   - [Safe In-Place Editing & Multi-File Batches](#safe-in-place-editing--multi-file-batches)
   - [Piping & Silent Mode](#piping--silent-mode)
   - [Filenames Starting with a Dash (`--`)](#filenames-starting-with-a-dash---)
5. [Complete Options Reference](#complete-options-reference)
6. [Troubleshooting](#troubleshooting)

---

## Installation

### Using `go install` (Recommended)

Requires Go 1.22 or later:

```bash
go install github.com/Anyrta/repx/v2@latest
```

### Build from Source

```bash
git clone https://github.com/Anyrta/repx.git
cd repx
go build -o repx .
sudo mv repx /usr/local/bin/repx
```

> Looking for the legacy Bash version (`v1.2.0`)? It is preserved on the [`legacy-bash`](https://github.com/Anyrta/repx/tree/legacy-bash) branch.

Verify the installation:

```bash
repx --version
```

---

## Basic Syntax

`repx` reads either from one or more files, or directly from standard input (`stdin`):

```text
repx [file...] [options]
cat [file] | repx [options]
```

Options can be placed before or after filenames.

---

## Execution Order

When you combine multiple flags in a single command, `repx` applies them to each line in this exact sequence:

1. **`--trim`** — Strips leading and trailing whitespace.
2. **`--skip-empty`** — Leaves empty lines untouched and skips remaining transforms on them.
3. **`--keep` / `--drop`** — Filters lines before any modification or numbering.
4. **`--dedup`** — Drops duplicate lines while preserving original order (respects `-I` if set).
5. **`--upper` / `--lower`** — Converts line casing.
6. **`-s` / `-r`** — Performs literal find-and-replace in the order given.
7. **`-af` / `-ae`** — Prepends prefix and appends suffix.
8. **`-t`** — Renders the final template using `{line}` and `{n}` (1-based output line counter).

Because filtering and deduplication run **before** templating, `{n}` always counts only the lines that actually appear in the output.

---

## Real-World Recipes

### Find, Replace & Delete

Replace multiple patterns in a single pass (each `-s` must be paired with an `-r`):

```bash
echo "http://old.example.com/v1" | repx -s "http://" -r "https://" -s "/v1" -r "/v2"
```

Output:
```text
https://old.example.com/v2
```

Delete matched text by passing an empty replacement string `""`:

```bash
echo "user:admin [DEBUG]" | repx -s " [DEBUG]" -r ""
```

Case-insensitive matching with `-I` (`--ignore-case`):

```bash
echo "Error ERROR error" | repx -I -s "error" -r "warn"
```

Output:
```text
warn warn warn
```

---

### Line Templating (`-t`)

Use `{line}` for the transformed line and `{n}` for the output line number:

```bash
printf "alpha.example.com\nbeta.example.com\n" | repx -t "curl -s https://{line} -o out_{n}.txt"
```

Output:
```text
curl -s https://alpha.example.com -o out_1.txt
curl -s https://beta.example.com -o out_2.txt
```

Combine `--trim`, `--dedup`, and `-t` to generate clean commands from messy input:

```bash
cat raw_targets.txt | repx --trim --dedup -t "{n}. https://{line}"
```

---

### Filtering & Deduplication

Keep only lines containing a keyword and drop unwanted matches:

```bash
printf "api.example.com\ndev.example.com\nadmin.test.com\n" | repx --keep "example.com" --drop "dev."
```

Output:
```text
api.example.com
```

Remove duplicate lines without sorting (unlike `sort -u`, original order stays intact):

```bash
printf "z\na\nz\nb\na\n" | repx --dedup
```

Output:
```text
z
a
b
```

---

### Safe In-Place Editing & Multi-File Batches

Always preview risky edits first with `-n` (`--dry-run`). No files will be touched:

```bash
repx targets.txt -i -n -s "http://" -r "https://"
```

Apply changes in place with `.bak` backups using `-i -b`:

```bash
repx *.txt -i -b -s "http://" -r "https://"
```

> `repx` writes to a temporary file in the same directory as the target file and atomically renames it into place only after processing succeeds, preventing half-written files on interruption.

---

### Piping & Silent Mode

When feeding `repx` output into another CLI tool, use `-q` / `--quiet` / `--silent` to suppress banners and status logs:

```bash
cat subs.txt | repx --silent --dedup -af "https://" | httpx
```

To inspect line-by-line changes while debugging, enable `-v` (`--verbose`):

```bash
repx data.txt -i -n -v -s "foo" -r "bar"
```

---

### Filenames Starting with a Dash (`--`)

Use `--` to mark the end of options so filenames beginning with `-` are treated as files instead of flags:

```bash
repx -af "> " -- -weird-file.txt
```

---

## Complete Options Reference

| Flag | Long Flag | Argument | Description |
| :--- | :--- | :--- | :--- |
| `-h` | `--help` | — | Display help message |
| `-V` | `--version` | — | Display version information |
| `-v` | `--verbose` | — | Show per-line `[DBG]` logs on `stderr` |
| `-q` | `--quiet`, `--silent` | — | Suppress banner and status logs |
| `-af` | `--add-first` | `<text>` | Prepend `<text>` to each line |
| `-ae` | `--add-end` | `<text>` | Append `<text>` to each line |
| `-s` | `--select` | `<text>` | Literal text to search for (non-empty) |
| `-r` | `--replace` | `<text>` | Replacement text (`""` to delete) |
| `-t` | `--template` | `<tpl>` | Format line using `{line}` and `{n}` |
| `-I` | `--ignore-case` | — | Case-insensitive match for replace, filters, and dedup |
| | `--keep` | `<text>` | Keep only lines containing `<text>` |
| | `--drop` | `<text>` | Drop lines containing `<text>` |
| | `--dedup` | — | Remove duplicate lines, preserving order |
| | `--upper` | — | Convert each line to uppercase |
| | `--lower` | — | Convert each line to lowercase |
| `-o` | `--output` | `<file>` | Write output to `<file>` (single input only) |
| `-i` | `--in-place` | — | Edit input file(s) directly |
| `-b` | `--backup` | — | Create a `.bak` backup before overwriting |
| `-n` | `--dry-run` | — | Preview output without modifying files |
| | `--trim` | — | Trim leading and trailing whitespace |
| | `--skip-empty` | — | Leave empty lines untouched |
| `--` | | — | End of options |

---

## Troubleshooting

- **`go: command not found` when installing**
  Install Go (1.22+) from [go.dev](https://go.dev/dl/) or via your package manager (`pkg install golang` on Termux, `brew install go` on macOS).
- **`repx: command not found` after `go install`**
  Make sure your Go bin directory is in your `PATH`:
  ```bash
  export PATH="$(go env GOPATH)/bin:$PATH"
  ```
- **`Cannot use -o/--output with multiple input files`**
  `-o` only supports a single input file or `stdin`. Use `-i/--in-place` when editing multiple files.
- **`Each -s (--select) must have a corresponding -r (--replace)`**
  Every `-s` flag requires its own `-r` flag. To delete text, pass `-r ""`.