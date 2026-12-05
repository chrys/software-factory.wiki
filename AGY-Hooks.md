# Antigravity CLI (`agy`) Safety & Lifecycle Hooks

Deterministic shell hooks for **Antigravity CLI (`agy`)** that enforce hard safety guardrails, gate destructive Git/SQL actions, inject runtime reminders, and log tool execution—without relying solely on prompt instructions.

All hook scripts and configuration templates live in [`chrys/software-factory/agy_hooks`](https://github.com/chrys/software-factory/tree/main/agy_hooks) and are symlinked into `~/.gemini/config/hooks/`.

> **Runtime Note:** Hooks execute reliably in the `agy` CLI (`v1.x+`). In the Antigravity IDE/desktop UI, hook firing is less consistent—keep workspace rules (`.agents/rules/` or `AGENTS.md`) active alongside CLI hooks.

---

## 1. Repository & Local Layout

### Repository Files (`agy_hooks/`)
* [`hooks.json.example`](https://github.com/chrys/software-factory/blob/main/agy_hooks/hooks.json.example) — Hook bundle template defining `PreInvocation`, `PreToolUse`, `PostToolUse`, `PostInvocation`, and `Stop` entries.
* [`guard-pretool.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/guard-pretool.sh) — Pre-tool guard for `run_command` that hard-blocks destructive file deletion (`rm`, `unlink`, `shred`, `find -delete`, `mv ... .Trash`), privilege escalation (`sudo`/`su`/`doas`), raw disk commands, and reading/exfiltrating secret files (`.env`, SSH keys, `.pem`, credentials), while gating destructive Git (`push --force`, `reset --hard`, `clean -f`, `branch -D`) and SQL (`DROP`/`TRUNCATE`) commands for explicit user approval.
* [`pre-invocation.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/pre-invocation.sh) — Injects a concise safety policy reminder (`injectSteps`) at the start of each invocation.
* [`audit-posttool.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/audit-posttool.sh) — Appends tool names and commands to `audit.log` after tool execution.
* [`post-invocation.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/post-invocation.sh) — Appends a `PostInvocation` completion marker to `audit.log`.
* [`stop-check.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/stop-check.sh) — Checks whether tracked Git files were deleted in the working tree before allowing the agent loop to stop.

### Runtime Symlink Layout (`~/.gemini/config/`)
```text
~/.gemini/config/
├── hooks.json                  # Generated from hooks.json.example with resolved home path
└── hooks/
    ├── guard-pretool.sh    -> <path-to-software-factory>/agy_hooks/guard-pretool.sh
    ├── pre-invocation.sh   -> <path-to-software-factory>/agy_hooks/pre-invocation.sh
    ├── audit-posttool.sh   -> <path-to-software-factory>/agy_hooks/audit-posttool.sh
    ├── post-invocation.sh  -> <path-to-software-factory>/agy_hooks/post-invocation.sh
    ├── stop-check.sh       -> <path-to-software-factory>/agy_hooks/stop-check.sh
    └── audit.log             # Runtime log file (kept local, not committed)
```

---

## 2. Lifecycle Events Overview

| Event | Schema Style | Hook Script | Purpose |
| :--- | :--- | :--- | :--- |
| **`PreInvocation`** | Flat handler array | [`pre-invocation.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/pre-invocation.sh) | Injects a runtime safety reminder (`injectSteps`) at turn start. |
| **`PreToolUse`** | `{ "matcher", "hooks" }` | [`guard-pretool.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/guard-pretool.sh) | Hard-blocks dangerous `run_command` actions and gates destructive Git/SQL commands. |
| **`PostToolUse`** | `{ "matcher", "hooks" }` | [`audit-posttool.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/audit-posttool.sh) | Logs tool calls and commands to `audit.log`. |
| **`PostInvocation`** | Flat handler array | [`post-invocation.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/post-invocation.sh) | Logs turn completion timestamps to `audit.log`. |
| **`Stop`** | Flat handler array | [`stop-check.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/stop-check.sh) | Blocks stopping if tracked Git files were deleted in the working tree. |

---

## 3. Setup & Symlink Installation

1. **Clone the repository and ensure scripts are executable:**
   ```bash
   git clone https://github.com/chrys/software-factory.git
   cd software-factory/agy_hooks
   chmod +x *.sh
   ```
2. **Symlink the repository scripts into `~/.gemini/config/hooks/`:**
   ```bash
   mkdir -p ~/.gemini/config/hooks
   for f in "$(pwd)/"*.sh; do
     ln -sf "$f" "$HOME/.gemini/config/hooks/$(basename "$f")"
   done
   ```
3. **Create `~/.gemini/config/hooks.json` from [`hooks.json.example`](https://github.com/chrys/software-factory/blob/main/agy_hooks/hooks.json.example):**
   ```bash
   sed "s|/Users/<your-username>|$HOME|g" hooks.json.example > ~/.gemini/config/hooks.json
   ```

---

## 4. Verification & Gotchas

* **Check symlinks and permissions:** Run `ls -la ~/.gemini/config/hooks/*.sh` to verify every script points (`->`) to `software-factory/agy_hooks/` and has executable (`x`) permissions.
* **Check `agy` registration:** Start an `agy` session and run `/hooks` to confirm `safety-guardrails` loads all 5 lifecycle hooks without errors.
* **Test policy enforcement:** Ask `agy` to remove a test file and confirm both `rm` and `mv ... ~/.Trash/` are denied by [`guard-pretool.sh`](https://github.com/chrys/software-factory/blob/main/agy_hooks/guard-pretool.sh).
* **Always exit `0` on denials:** Policy hooks must return exit code `0` with top-level JSON (`{"allow_tool": false, "deny_reason": "..."}`); non-zero exit codes are treated as hook crashes.
* **Use full paths and non-zero timeouts:** `agy` does not expand `~` inside JSON command paths, and a `0` timeout immediately kills the hook subprocess.