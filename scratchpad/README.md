# scratchpad/

Scratch space for agents (and humans). **Everything here is git-ignored**
except this README and the `.gitkeep` marker.

Agents are free to write, rename, and delete files in this folder without
asking: exploratory scripts, intermediate dumps, draft figures, throwaway
analyses, notes-to-self. Nothing here is part of the replication package.

Not to be confused with an agent's own session temp directory, which lives
outside the repo and is wiped between sessions. This folder persists, and a
human can see what is in it — that is the point. Work an agent might want
promoted belongs here, not there.

## Promotion

A file leaves the scratchpad only when a **human says "promote it"**. On
promotion it is moved (not copied) into its real home and cleaned up to
project standard:

- reusable build/cleaning code  → `code/build/`
- processing / transformation   → `code/process/`
- analysis & results code       → `code/analyze/`
- a written-up finding or memo  → `notes/`
- paper or slide content        → `products/`

Because this folder is ignored, do not rely on it for anything you want to
keep. If it matters, promote it. Never `git add` this folder, and never use
`git add -A` or `git add .` in the repo.

Genuinely throwaway files that will never be promoted belong in `tmp/`.
