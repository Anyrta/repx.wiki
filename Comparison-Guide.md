# Why `repx`? A Practical Comparison with Unix Text Tools

Classic Unix tools like `sed`, `grep`, and `awk` are powerful and pre-installed almost everywhere. However, for everyday line-by-line text transformation—cleaning recon lists, reformatting URLs, or safely updating config files—chaining them together often creates unreadable, error-prone one-liners.

**`repx`** is a fast, zero-dependency Go CLI designed to replace those multi-pipe chains with a **single process**, **readable flags**, and **cross-platform safety**.

---

## 1. Side-by-Side Pipeline Comparison

### Scenario: Clean subdomain output, filter environments, deduplicate, and prepend `https://`

**Traditional Unix chain (`sed` + `grep` + `awk`):**
```bash
subfinder -d target.com -silent \
  | sed 's/^[[:space:]]*//;s/[[:space:]]*$//' \
  | grep -v '^$' \
  | grep -vE '(dev\.|staging\.)' \
  | awk '!seen[$0]++' \
  | sed 's/^/https:\/\//' \
  | httpx -silent
```

**With `repx`:**
```bash
subfinder -d target.com -silent \
  | repx -q --trim --skip-empty --drop "dev." --drop "staging." --dedup -af "https://" \
  | httpx -silent
```

Both produce the exact same `stdout`. The difference is how you write, read, and run them:
- **1 process instead of 5:** No spawning separate `sed`, `grep`, and `awk` subprocesses.
- **No escaping gymnastics:** No need to escape `/` or wrestle with POSIX regex syntax for literal strings.
- **Fixed execution order:** You never have to debug whether `sed` ran before `awk` or vice versa.

---

## 2. Common Task Cheat Sheet

| Task | Classic (`sed` / `grep` / `awk`) | `repx` |
| :--- | :--- | :--- |
| **Literal replace with `/`** | `sed 's/http:\/\//https:\/\//g'` | `repx -s "http://" -r "https://"` |
| **Case-insensitive replace** | `sed 's/hello/hi/Ig'` *(GNU only)* | `repx -I -s "hello" -r "hi"` |
| **Regex replace** | `sed -E 's/[0-9]+/NUM/g'` | `repx -E -s '[0-9]+' -r 'NUM'` |
| **Deduplicate (keep order)** | `awk '!seen[$0]++'` | `repx --dedup` |
| **Keep + drop filters** | `grep "api" \| grep -v "dev"` | `repx --keep "api" --drop "dev"` |
| **Append only new unique lines** | `anew targets.txt` *(separate tool)* | `repx -a targets.txt` |
| **Numbered line templating** | `awk '{print NR ": https://" $0}'` | `repx -t "{n}: https://{line}"` |
| **Trim leading/trailing spaces** | `sed 's/^[[:space:]]*//;s/[[:space:]]*$//'` | `repx --trim` |
| **Safe in-place edit + backup** | `sed -i.bak ...` *(differs on GNU vs BSD)* | `repx file.txt -i -b ...` |
| **Dry-run preview** | Manual temp file / redirect | `repx file.txt -i -n ...` |

---

## 3. Why `repx` Feels Simpler

### 1. Literal-first, Regex when you want it
By default, `-s`, `--keep`, and `--drop` treat your input as **plain literal text**. URLs, dots, slashes, and brackets work without escaping. When you actually need pattern matching, add **`-E` (`--regexp`)**.

### 2. Predictable Execution Order
Every line processed by `repx` follows one fixed pipeline:
1. `--trim` — Remove leading/trailing whitespace
2. `--skip-empty` — Leave empty lines untouched
3. `--keep` / `--drop` — Filter lines
4. `--dedup` — Remove duplicates (preserving order)
5. `--upper` / `--lower` — Convert case
6. `-s` / `-r` — Find and replace (literal or `-E` regex)
7. `-af` / `-ae` — Add prefix and suffix
8. `-t` — Apply line template (`{line}` and `{n}`)

### 3. Safe In-Place Editing Across OSes
`sed -i` behaves differently on Linux (GNU), macOS (BSD), and Windows. `repx` uses atomic temporary files, optional `.bak` backups (`-b`), and dry-run previews (`-n`) identically across Linux, macOS, Termux, and Windows.

### 4. Built-in `anew`-style Append Mode (`-a`)
Instead of piping into a separate deduplication tool, `-a <file>` (`--append <file>`) reads existing lines from `<file>`, appends only new unique lines, and prints those new lines to `stdout` so you can keep piping:

```bash
subfinder -d target.com -silent \
  | repx -q --trim --skip-empty -a targets.txt \
  | httpx -silent
```

### 5. Clean Pipelines by Design
Banners and status logs (`[INF]`, `[OK]`, `[WRN]`, `[ERR]`, `[DBG]`) go strictly to `stderr`. Pass `-q` (`--silent`) whenever you want zero log noise.

---

## 4. How `repx` Compares to Similar Open-Source Tools

| Tool | Language | Best For | Compared to `repx` |
| :--- | :--- | :--- | :--- |
| **`sed` / `grep` / `awk`** | C | Pre-installed universal scripting | Always available, but requires chaining multiple processes and remembering cryptic syntax. |
| **[`chmln/sd`](https://github.com/chmln/sd)** | Rust | Fast search & replace | Great for find-and-replace, but no built-in `--dedup`, `--keep/--drop`, `--trim`, or `-t` templating. |
| **[`tomnomnom/anew`](https://github.com/tomnomnom/anew)** | Go | Append + dedup into a file | Minimal and focused, while `repx` includes `-a` alongside filtering, replacing, and formatting. |
| **`repx`** | Go | All-in-one line transformer | Single zero-dependency binary combining filtering, dedup, regex/literal replace, templating, and safe in-place edits. |

---

## 5. When Should You *Not* Use `repx`?

`repx` is designed for **simplicity and line-by-line workflows**, not to replace every Unix utility:
- On a remote server where you cannot install binaries, stick to `sed`/`grep`/`awk`.
- For complex multi-line parsing, CSV/JSON querying, or full programming logic, use `jq`, `awk`, Python, or Go.
- For daily terminal pipelines, recon list cleanup, config updates, and readable shell scripts, `repx` saves time and mental overhead.