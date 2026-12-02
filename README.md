# RustComp

**Stop wasting time waiting for Rust to compile.**

A lightweight CLI wrapper around `cargo` built for AI coding agents and automated workflows. Instead of guessing sleep durations or polling build status, `rustcomp` executes your `cargo` command, waits for exact completion, filters out noisy dependency logs, and returns a concise, actionable summary the moment the build finishes.

---

## Why RustComp?

When AI agents run `cargo build`, `cargo test`, or `cargo check`, two things typically go wrong:

1. **Sleep Guesswork:** Agents run builds in the background and guess how long to wait (`sleep 15`, `sleep 30`), either waking up too early (wasting tool turns) or waiting too long after the build already finished.
2. **Context Bloat:** Verbose `Compiling ...` lines for hundreds of dependencies flood the agent's context window, burying actual compiler errors.

**RustComp** solves both by acting as a synchronous, signal-focused bridge between the agent and `cargo`.

---

## Installation

### From Source (Cargo)

```bash
cargo install --path .
```

*(Once published to crates.io)*

```bash
cargo install rustcomp
```

---

## Usage

Prefix any standard `cargo` command with `rustcomp`:

```bash
rustcomp cargo build
rustcomp cargo build --release
rustcomp cargo test -p my_crate
rustcomp cargo check --workspace
```

### Options

| Flag | Description |
| :--- | :--- |
| `--json` | Output structured JSON telemetry instead of human/agent text summary |
| `--heartbeat <SEC>` | Emit a compact progress line every `<SEC>` seconds to prevent shell tool timeouts (default: `25`) |
| `--full-log` | Print the complete `cargo` output instead of filtering dependency noise |
| `--log-path <PATH>` | Save the full raw build log to a custom path (default: `/tmp/rustcomp-<id>.log`) |

---

## Example Output

### Compact Mode (Default)

When a build succeeds:

```text
[rustcomp] status=ok duration=4.21s warnings=1 log=/tmp/rustcomp-a8f3c.log
```

When a build fails:

```text
[rustcomp] status=error exit_code=1 duration=6.84s errors=1 warnings=0 log=/tmp/rustcomp-b91e2.log

error[E0308]: mismatched types
  --> src/main.rs:14:22
   |
14 |     let count: u32 = "42";
   |                ---   ^^^^ expected `u32`, found `&str`
```

### JSON Mode (`--json`)

```bash
rustcomp --json cargo check
```

```json
{
  "status": "error",
  "exit_code": 1,
  "duration_ms": 6840,
  "errors": 1,
  "warnings": 0,
  "log_file": "/tmp/rustcomp-b91e2.log",
  "diagnostics": [
    {
      "level": "error",
      "code": "E0308",
      "message": "mismatched types",
      "file": "src/main.rs",
      "line": 14,
      "column": 22
    }
  ]
}
```

---

## Agent System Prompt Snippet

Add this to your agent's instructions (`CLAUDE.md`, `.cursorrules`, or system prompt) so it uses `rustcomp` automatically:

```markdown
- Always run Cargo commands through `rustcomp` (e.g., `rustcomp cargo check`, `rustcomp cargo test`).
- Do not background `cargo` commands or use `sleep` to wait for compilation; `rustcomp` returns immediately upon build completion.
```

---

## Roadmap

- [x] Synchronous `cargo` command passthrough with exact exit-code forwarding
- [ ] Structured diagnostic parsing via `cargo --message-format=json`
- [ ] Configurable heartbeat intervals to keep long-running shell tools alive
- [ ] Build cache & incremental vs. clean build detection

---

## License

MIT
