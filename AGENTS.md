# Agent rules

Short version. Full detail in [README.md](README.md).

## Workspace
- Scratch goes in `scratchpad/` (git-ignored). Throwaway files go in `tmp/`.
- Nothing leaves `scratchpad/` until a human says **"promote it"** → then move it to
  `code/{build,process,analyze}/`, `notes/` or `products/`.
- Never `git add` `scratchpad/`, and never use `git add -A` or `git add .`.
- Summarize finished work as a note in `notes/`, and update `notes/STATUS_OVERVIEW.md`
  (link it under Open or Resolved).
- Read papers from `literature/fulltext/`; don't guess from titles.

## Data
- `data/input` = raw, read-only, lives outside the repo. `data/intermediate` =
  in-between files. `data/final` = what `code/analyze/` reads. None are tracked.
- Restricted inputs and everything derived from them stay in `restricted/`. When
  in doubt, treat as restricted.

## Products and Overleaf
- `products/` holds the paper and slides, usually a git subtree over an Overleaf
  project. The main text is **read-only**: propose wording in chat, never edit it.
- Subtree commands run from the repo root. Always `git subtree pull` before
  `git subtree push`. **Merge, never rebase** across the subtree merge commits.
- Pushing to `origin` and to `overleaf` are separate operations. Commit or push
  only when explicitly asked; never infer authorization.

## How to write code
- **Simplest thing that solves the problem.** Nothing speculative — no features,
  flexibility, or config that wasn't asked for.
- **No abstractions or helpers for single-use code.** Generalize only when there
  is a real second caller, not in anticipation of one.
- **Optimize for human readability.** Clear names, obvious control flow; match the
  surrounding style.
- **Surgical changes.** Touch only what the task needs; don't refactor or reformat
  adjacent code that isn't broken.
- **Surface uncertainty.** State assumptions; if something is ambiguous, ask
  instead of silently picking.
