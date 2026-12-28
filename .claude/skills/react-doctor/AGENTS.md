# React Doctor

Use when finishing a feature, fixing a bug, before committing React code, or when the user asks to scan, triage, or clean up React diagnostics.

Scans React codebases for security, performance, correctness, and architecture issues. Outputs a 0–100 health score.

## After making React code changes

```bash
npx react-doctor@latest --verbose --scope changed
```

For general cleanup, run `npx react-doctor@latest --verbose`; for a focused UI audit, run `npx react-doctor@latest design --verbose`. For the full `/doctor` triage workflow and rule configuration, follow `SKILL.md` and `references/explain.md`.

Fix regressions and errors before committing.
