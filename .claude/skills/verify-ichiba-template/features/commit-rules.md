# Commit rules

Commit messages drive per-plugin releases, so the template checks them. commitlint allows only scopes that name a `plugins/` folder, plus `deps` and `release`. `bin/check-plugin-scope.sh` refuses a commit that touches two plugins. CI runs both on every pull request, and a user runs them locally after `pnpm install`.

## Sub-features

- `commit-scope-enum` rejects a scope that names no plugin.
- `commit-scope-plugin` accepts a scope that names a plugin folder.
- `commit-unscoped` accepts an unscoped type such as `docs:`.
- `commit-cross-plugin` rejects a commit that touches two plugin folders.

## How to get to it (user POV)

- Open a pull request. The `commits` job in `validate.yml` lints every commit and the PR title, then runs the cross-plugin check.
- Locally, after the Customization Checklist's `pnpm install`, pipe a message into `pnpm exec commitlint`, or run `pnpm commitlint` for `origin/main..HEAD`.
- Run `bash bin/check-plugin-scope.sh <base> <head>`.

## Driving it with control-marketplace

Preconditions:

- `add-plugin-manual` is done in this run, so `hello-marketplace` is the only plugin folder.
- Node 24 or later and pnpm 10 are on PATH.

- **Install tooling.** Run `control-marketplace copy "$RUN" commit-install -- pnpm install --frozen-lockfile`. Exit `0`.
- **Bad scope.** Run `control-marketplace copy "$RUN" commit-scope-enum -- sh -c 'echo "feat(nope): add a thing" | pnpm exec commitlint'`. Exit `1`, and stdout has `scope must be one of [hello-marketplace, deps, release]`.
- **Plugin scope.** Run `control-marketplace copy "$RUN" commit-scope-plugin -- sh -c 'echo "feat(hello-marketplace): add a greeting" | pnpm exec commitlint'`. Exit `0`.
- **Unscoped.** Run `control-marketplace copy "$RUN" commit-unscoped -- sh -c 'echo "docs: add an install line" | pnpm exec commitlint'`. Exit `0`.
- **Cross-plugin commit.** Write `$COPY/plugins/hello-marketplace/README.md` containing `# Hello` and `$COPY/plugins/second-plugin/README.md` containing `# Second`. Run `control-marketplace copy "$RUN" commit-cross-plugin-stage -- git add -A`, then `control-marketplace copy "$RUN" commit-cross-plugin-commit -- git commit -m "docs: add two plugin readmes"`. Exit `0`, because no manifest is staged.
- **Refused by the check.** Run `control-marketplace copy "$RUN" commit-cross-plugin-check -- bash bin/check-plugin-scope.sh HEAD~1 HEAD`. Exit `1`, and stderr has `touches multiple plugins:` followed by `hello-marketplace` and `second-plugin`.

## Gotchas

- `pnpm commitlint`, the package script, lints from `origin/main`. A fresh copy has no `origin`, so there it exits `1`. Drive `pnpm exec commitlint` with a message on stdin instead, and report `pnpm commitlint` itself as unverified in a local run.
- When `pnpm` isn't on PATH but mise is, put `mise exec --` in front of the command after `--`, as in `-- mise exec -- sh -c '...'`.
- commitlint reads its scope list from the `plugins/` folders on disk each time it runs. Adding `second-plugin` makes `second-plugin` a valid scope from then on.
- The `commits` job runs only on pull requests. A push to `main` skips it.
