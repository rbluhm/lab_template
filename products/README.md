# products/

Papers, slide decks and anything else written *about* the analysis, as opposed
to the code that produces it. Exhibits are generated into `output/` by the
analysis code and copied in here; the prose lives here.

## Overleaf as a git subtree

The intended pattern: coauthors write on Overleaf, the repo owns the exhibits,
and `products/` is a **git subtree** over the Overleaf project so the two stay
in one history. One Overleaf project can hold several documents — a paper and a
slide deck, say — which keeps `references.bib` and the exhibit folders shared.

To graft an existing Overleaf project (its git branch is usually `main`;
`git subtree add` requires the prefix not to exist yet):

```bash
git remote add overleaf https://git@git.overleaf.com/<project-id>
git subtree add --prefix=products overleaf main --squash
```

Then, always pulling before pushing because coauthors edit continuously:

```bash
git subtree pull --prefix=products overleaf main --squash -m "Merge latest Overleaf"
git subtree push --prefix=products overleaf main
```

## Rules

- **Merge, never rebase.** Rebasing across the subtree merge commits corrupts
  the split history. Use `git pull --no-rebase` from `origin`.
- Subtree commands run from the repo root, never from inside `products/`.
- Pushing to `origin` and pushing to `overleaf` are separate operations, and
  neither is implied by the other.
- **The main text is read-only for agents.** Propose wording in chat; only
  exhibit files and notes under `products/` are written directly.
- Overleaf has no `../..`: everything a document includes must live inside
  `products/`. Copy exhibits in from `output/` rather than pointing at it.
- Overleaf compiles **one main document per project**, and that setting is
  shared by every collaborator. Build the other documents locally.
- Keep the Overleaf token out of the remote URL — let git's credential helper
  hold it, so the URL stays safe to print.
