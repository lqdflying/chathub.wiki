# Release Workflow

ChatHub uses a canary → GA promotion workflow. Docker images are built on tag pushes only.

---

## Versioning

- Version scheme: `v2.x.x` (ChatHub independent versioning, unrelated to upstream v1.x). Current GA is v2.0.0; the next canary is `v2.0.1-canary.N`.
- GA tags: `v*.*.*` → pushes `lqdflying/chathub:X.Y.Z` and `:latest`
- Canary tags: `v*.*.*-canary.*` → pushes `lqdflying/chathub:X.Y.Z-canary.N` (does not touch `:latest`)

---

## Branch Strategy

For every fix or feature:
1. Never implement directly on `main`.
2. If currently on `main`, create `fix/<slug>` or `feat/<slug>` from the current HEAD before editing.
3. If already on a non-`main` work branch, continue there by default unless the work is clearly unrelated or needs isolation.
4. Commit with a gitmoji prefix (e.g. `🐛 fix(scope): ...`, `✨ feat(scope): ...`).
5. Do not bump `package.json` on the feature branch.

---

## Canary Flow

1. Pick the canary version -- always a pre-release of the **next unreleased** version:
   - Read `package.json` version (= last GA, e.g. `3.4.38`)
   - If a GA tag for that version exists, canary = `vX.Y.(Z+1)-canary.N`
   - Otherwise canary = `vX.Y.Z-canary.N`
   - Find `N`: highest existing canary for that version + 1
     ```bash
     git tag -l 'vX.Y.Z-canary.*' | sort -V | tail -1
     ```
2. Push the branch and tag:
   ```bash
   git push -u origin <branch>
   git tag vX.Y.Z-canary.N
   git push origin vX.Y.Z-canary.N
   ```
3. Verify the build:
   ```bash
   gh run list -R lqdflying/chathub --workflow=docker-release.yml --limit 3
   ```
4. Do not merge to `main` until the canary image has been tested.

---

## GA Promotion (after canary passes)

1. Merge the feature branch into `main`:
   ```bash
   git checkout main
   git merge <branch>
   ```
2. Bump `package.json` version on `main`:
   ```bash
   sed -i 's/"version": "old"/"version": "new"/' package.json
   git add package.json
   git commit -m "🔖 chore: bump version to vX.Y.Z"
   ```
3. Tag and push:
   ```bash
   git tag vX.Y.Z
   git push origin main
   git push origin vX.Y.Z
   ```
4. Create a GitHub Release:
   ```bash
   gh release create vX.Y.Z -R lqdflying/chathub \
     --title "vX.Y.Z — <short summary>" \
     --notes "$(cat <<'EOF'
   ## Highlights
   - summarized from git log between previous GA and this tag

   ## What's Changed
   (details...)

   ---
   Full diff: https://github.com/lqdflying/chathub/compare/vPREV...vNEW
   EOF
   )"
   ```

---

## Docker Build Triggers

`.github/workflows/docker-release.yml` reacts to:

| Tag pattern | Docker tags |
|---|---|
| `v*.*.*` | `X.Y.Z` + `latest` |
| `v*.*.*-canary.*` | `X.Y.Z-canary.N` only |

The workflow frees unused runner disk (`docker system prune`) before building to avoid "No space left on device" errors on `ubuntu-latest`.

---

## Recover from a Wrong Tag

```bash
gh run cancel <run-id> -R lqdflying/chathub
git push --delete origin vBAD && git tag -d vBAD
git tag vGOOD && git push origin vGOOD
```

---

## Branch Cleanup

After a branch is merged into `main` and the GA tag has shipped:

```bash
git checkout main
git pull origin main

# Delete locally
git branch -d <branch>

# Delete on origin
git push origin --delete <branch>

# Verify
git fetch --prune origin
git branch -a
```

Always do this only when the user explicitly asks ("clean up branches", "delete merged branches") or as part of an explicit GA follow-up. Never delete `main` or branches with open work.

---

## Commit Policy

- Never commit, tag, or push without an explicit in-turn user instruction.
- Default while iterating: edit files, run checks, surface the diff for review.
- Commit messages use gitmoji prefixes (`🐛 fix:`, `✨ feat:`, `📝 docs:`, `🔖 chore:`, etc.).
- Only proceed with `git add` / `git commit` / `git tag` / `git push` when explicitly told to.
