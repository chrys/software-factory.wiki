# Antigravity CLI (`agy`) Safety & Lifecycle Hooks

Deterministic shell hooks for **Antigravity CLI (`agy`)** that enforce hard safety guardrails, gate destructive Git/SQL actions, inject runtime reminders, and log tool execution—without relying solely on prompt instructions.

> **Runtime Note:** Hooks execute reliably in the `agy` CLI (`v1.x+`). In the Antigravity IDE/desktop UI, hook firing is less consistent—keep workspace rules (`.agents/rules/` or `AGENTS.md`) active alongside CLI hooks.

---

## 1. Directory Layout

```text
~/.gemini/config/
├── [hooks.json](https://github.com/chrys/software-factory/blob/main/agy_hooks/hooks.json)
└── hooks/
    ├── guard-pretool.sh
    ├── pre-invocation.sh
    ├── audit-posttool.sh
    ├── post-invocation.sh
    ├── stop-check.sh
    └── audit.log          # Generated automatically at runtime (do not commit)