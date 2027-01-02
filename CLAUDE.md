@AGENTS.md

## Riêng cho Claude Code

- Soát PR bằng skill `/review-pr`. Skill tự gọi sub-agent `spec-reviewer`, `code-reviewer`, `security-reviewer` trong `.claude/agents/`.
- `/ship-sprint` chỉ chạy khi người dùng gọi.
