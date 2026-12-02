# AGENTS.md — Repository Tree

VS Code extension (`engines.vscode`): nested **Repository Tree** in Source Control. Read [`README.md`](README.md) for usage.

## Local install after every change

The locally loaded build is a symlink, not this repo path directly. `./scripts/install.sh` links the repo into `~/.cursor/extensions/benallfree.repo-tree-<version>` (the script's `EXT_DIR`).

After **any** change that affects the running extension:

- `src/**`
- `package.json` (commands, menus, views, version metadata)
- `scripts/install.sh`, `scripts/bump-build-version.mjs`

run:

```bash
npm test          # when you changed logic in src/
./scripts/install.sh
```

`install.sh` runs `npm install`, bumps the **`package.json` version** and the symlink folder to `{semver}-next-bN` (Extensions **Installation → Version** reads `package.json`), compiles, and removes stale `benallfree.repo-tree-*` symlinks. Build counters live in gitignored `.build-number` and `.build-base`.

- Do not end a coding task with only `npm run compile`. Compile without `install.sh` leaves the loaded extension stale.
- Install does not hot-reload the host. Reload the editor window to smoke-test.
- After pulling a new release, run `install.sh` again and reload.

## Release

Shipping a version is **`./scripts/release.sh`**, not `gh release create` alone.

Before release:

1. Set **`package.json`** and **`package-lock.json`** to clean semver (`0.3.0`, no `-next-bN` suffix). Restore from git if a dev install bumped it.
2. Move notes from **`[Unreleased]`** to **`## [X.Y.Z] - YYYY-MM-DD`** in **`CHANGELOG.md`**.
3. Commit release metadata (`Prepare X.Y.Z release`).

`./scripts/release.sh` then:

1. Refuses a non-semver `package.json` version or a missing CHANGELOG section
2. `npm test`
3. `npx @vscode/vsce package` → `repo-tree-X.Y.Z.vsix`
4. `git tag -a vX.Y.Z -m "Release X.Y.Z"` on `HEAD` (annotated)
5. `git push origin main`, then `git push origin vX.Y.Z`
6. `gh release create` with notes from CHANGELOG (`scripts/changelog-notes.mjs`), VSIX attached

Verify tags:

```bash
git fetch --tags
git tag -l 'v*'
git ls-remote --tags origin | grep vX.Y.Z
```

The release commit and tag must point at the same revision.

After a release, run `./scripts/install.sh` again. Dev builds show `{semver}-next-bN` in Extensions until `package.json` is reset to release semver for the next cut.

Do not:

- Publish with only `gh release create` and skip `git push origin vX.Y.Z`
- Run `release.sh` with `package.json` still on `-next-bN`
- Skip install after pulling a new release while using the dev symlink

## Layout

| Path | Role |
|------|------|
| `src/extension.ts` | Tree provider, commands, expansion session |
| `src/scmTree.ts` | Sections, nesting, path helpers |
| `src/gitRepo.ts` | Git API wrappers (stage, commit, diff) |
| `scripts/install.sh` | Local symlink install + build bump |
| `scripts/release.sh` | Test, VSIX, annotated tag, push, GitHub release |
