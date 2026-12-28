# Project skills

Skills live in `skills/<name>/SKILL.md`, together with their supporting files.
These are regular repository files, available after cloning without installing
the original global skills or plugins.

| Skill | Purpose | Source |
| --- | --- | --- |
| `use-modern-go` | Modern, version-specific Go guidelines | Modern Go Guidelines plugin, 1.1.1 |
| `react-doctor` | React diagnostics and code health | Global skill, version 1.2.0 |
| `gsap-react` | GSAP integration and cleanup in React | Global skill |
| `frontend-skill` | Frontend visual design and implementation | Global skill |
| `security-best-practices` | Security guidance for Go, JS/TS and Python | Global skill |
| `rust-best-practices` | Idiomatic Rust, safety and maintainability | Yapper project skill |
| `rust-port` | Port existing code to idiomatic Rust | Yapper project skill |
| `rust-review` | Review Rust code and report actionable findings | Yapper project skill |
| `typescript-best-practices` | TypeScript best practices | Yapper project skill |

Copies preserve original instructions, supporting files and bundled licenses.
Global updates do not modify these local copies.

The skill files are local; referenced tools have their own runtime requirements.
For example, `use-modern-go` requires Go and downloads its pinned CLI on first
use, while `react-doctor` runs through `npx`.
