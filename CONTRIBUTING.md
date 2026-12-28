# Contributing to Siren

## Commit message convention

This repository enforces **[Conventional Commits](https://www.conventionalcommits.org/)**
for every commit. The format is:

```
<type>(<optional scope>): <short description>
```

- **type** — one of: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`,
  `test`, `build`, `ci`, `chore`, `revert`.
- **description** — imperative mood, lower case, no trailing period
  (`add`, not `added` / `adds`).

Examples:

```
feat(panel): add operator login screen
fix(c2): correct agent check-in race condition
docs: add project README
chore: bump dependencies
```

## How it is enforced

Enforcement runs on **two layers**:

1. **Locally (fast feedback).** A Husky `commit-msg` hook runs
   [commitlint](https://commitlint.js.org/) on every `git commit`.
   To activate the hooks, install the dev tooling once:

   ```sh
   bun install
   ```

   This runs the `prepare` script and wires up the hooks under `.husky/`.

2. **Server-side (hard gate).** A GitHub **ruleset** on `main` rejects any
   push whose commit titles do not match the Conventional Commits pattern.

> **Note:** `git commit --no-verify` skips the *local* hook, but the GitHub
> ruleset still rejects a non-conforming push. Only a repository admin with
> explicit bypass permission can push past the ruleset.

## Setup

Requires [Bun](https://bun.sh) (see `packageManager` in `package.json`).

```sh
bun install
```
