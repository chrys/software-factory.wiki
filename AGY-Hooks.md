# Antigravity CLI (`agy`) Safety & Lifecycle Hooks

Deterministic shell hooks for **Antigravity CLI (`agy`)** that enforce hard safety guardrails, gate destructive Git/SQL actions, inject runtime reminders, and log tool execution—without relying solely on prompt instructions.

The source scripts and configuration template live in this repository under [`scripts/`](../scripts/) and [`hooks.json.example`](../hooks.json.example), and are symlinked into `~/.gemini/config/hooks/`.

> **Runtime Note:** Hooks execute reliably in the `agy` CLI (`v1.x+`). In the Antigravity IDE/desktop UI, hook firing is less consistent—keep workspace rules (`.agents/rules/` or `AGENTS.md`) active alongside CLI hooks.

---

## 1. Repository & Local Layout

### Repository Files
* [`hooks.json.example`](../hooks.json.example) — Hook bundle template defining `PreInvocation`, `PreToolUse`, `PostToolUse`, `PostInvocation`, and `Stop` entries.
* [`scripts/guard-pretool.sh`](../scripts/guard-pretool.sh) — Pre-tool guard for `run_command` that hard-blocks destructive file deletion (`rm`, `unlink`, `shred`, `find -delete`, `mv ... .Trash`), privilege escalation (`sudo`/`su`/`doas`), raw disk commands, and reading/exfiltrating secret files (`.env`, SSH keys, `.pem`, credentials), while gating destructive Git (`push --force`, `reset --hard`, `clean -f`, `branch -D`) and SQL (`DROP`/`TRUNCATE`) commands for explicit user approval.
* [`scripts/pre-invocation.sh`](../scripts/pre-invocation.sh) — Injects a concise safety policy reminder (`injectSteps`) at the start of each invocation.
* [`scripts/audit-posttool.sh`](../scripts/audit-posttool.sh) — Appends tool names and commands to `audit.log` after tool execution.
* [`scripts/post-invocation.sh`](../scripts/post-invocation.sh) — Appends a `PostInvocation` completion marker to `audit.log`.
* [`scripts/stop-check.sh`](../scripts/stop-check.sh) — Checks whether tracked Git files were deleted in the working tree before allowing the agent loop to stop.

### Runtime Symlink Layout (`~/.gemini/config/`)
```text
~/.gemini/config/
├── hooks.json                  # Generated from hooks.json.example with resolved home path
└── hooks/
    ├── guard-pretool.sh    -> <repo>/agy_hooks/guard-pretool.sh
    ├── pre-invocation.sh   -> <repo>/scripts/pre-invocation.sh
    ├── audit-posttool.sh   -> <repo>/scripts/audit-posttool.sh
    ├── post-invocation.sh  -> <repo>/scripts/post-invocation.sh
    ├── stop-check.sh       -> <repo>/scripts/stop-check.sh
    └── audit.log             # Runtime log file (kept local, not committed)