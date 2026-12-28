# Claude Code project skills

Claude Code discovers project skills at `.claude/skills/<name>/SKILL.md`.
Each skill includes YAML frontmatter (`name` and `description`) and Markdown
instructions, plus its supporting files.

Documentation: https://code.claude.com/docs/en/skills

## Included skills

- `/use-modern-go` — modern Go guidelines.
- `/react-doctor` — React diagnostics and code health.
- `/gsap-react` — GSAP integration in React.
- `/frontend-skill` — frontend visual design and implementation.
- `/security-best-practices` — security guidance for Go, JS/TS and Python.
- `/rust-best-practices` — idiomatic Rust, safety and maintainability.
- `/rust-port` — port existing code to idiomatic Rust.
- `/rust-review` — review Rust code and report actionable findings.
- `/typescript-best-practices` — TypeScript best practices.

Invoke these names directly or let Claude select a relevant skill from its
description. Use `/react-doctor` for the project React diagnostics skill;
Claude Code's built-in `/doctor` serves a different purpose.

These are complete local copies of `.agents/skills`, including supporting
files and bundled licenses. No symlinks or global installation are required.
The Rust and TypeScript skills were copied from the Yapper project.
When updating shared skill content, update both directories together.
The included `agents/openai.yaml` files are metadata for OpenAI tools; Claude
Code uses `SKILL.md`.

Referenced tools retain their runtime requirements: the Go guidelines wrapper
requires Go and downloads its pinned CLI on first use; React Doctor uses `npx`.
