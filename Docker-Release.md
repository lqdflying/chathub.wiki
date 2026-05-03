# Docker Release

Releases are automated via GitHub Actions on version tags.

## Version Scheme

- `v1.0.0` → pushes `lqdflying/chathub:4.0.0` and `:latest` (GA only)
- `v1.0.0-canary.1` → pushes `lqdflying/chathub:4.0.1-canary.1` (does **not** touch `:latest`)

## GA Release

```bash
# 1. Verify all intended files are staged
git status

# 2. Bump version in package.json, then:
git add package.json && git commit -m "🔖 chore: bump version to vX.X.X"

# 3. Tag and push — GitHub Actions builds and pushes to Docker Hub
git tag vX.X.X && git push origin main && git push origin vX.X.X
```

## Canary Release

1. Branch off `main`: `fix/<slug>` or `feat/<slug>`
2. Commit on the branch with a gitmoji prefix
3. Determine canary version — always a pre-release of the **next unreleased** version:
   - If current GA is `4.0.0`, canary = `v1.0.0-canary.1` (increment patch, start at N=1)
4. Push branch and tag:
```bash
git push -u origin <branch>
git tag v1.0.0-canary.1
git push origin v1.0.0-canary.1
```

## Docker Build Details

The `docker-release.yml` workflow:
- Frees unused runner disk (preinstalled SDK trees, `docker system prune`) before `docker build`
- Builds on `ubuntu-latest`
- Pushes to `docker.io/lqdflying/chathub`

## Recovery

```bash
gh run cancel <run-id> -R lqdflying/chathub
git push --delete origin vBAD && git tag -d vBAD
git tag vGOOD && git push origin vGOOD
```
