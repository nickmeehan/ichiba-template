# ichiba-template verification map

This folder is the maintained source for verifying what a user of ichiba-template does. Read this index before driving a run, then use the matching feature file as the recipe. Launch, doctor, evidence and cleanup are in [../SKILL.md](../SKILL.md).

## Baseline preconditions

- A run was started with `control-marketplace launch`, and `control-marketplace doctor <run>` prints `ok` on every line.
- The copy starts as the template does. `.claude-plugin/marketplace.json` names `my-marketplace` with owner `your-name-or-org` and lists no plugins, and `plugins/` holds only `.gitkeep`.
- The copy's history is one `Initial commit`, with no `origin` remote and no pre-commit hook.
- The isolated config knows no marketplaces.
- Never drive a copy or config that this run did not launch.

## Driving conventions

- `control-marketplace` is `.claude/skills/verify-ichiba-template/control-marketplace`, run from the template checkout. `$RUN` is the id launch printed, `$COPY` is its `copy:` path and `$EVIDENCE` is its `evidence:` path. Shell state doesn't carry between tool calls, so write the values in.
- Use `copy` for what a user runs in their marketplace repo and `consumer` for what they run in another project.
- Name each label after its sub-feature ID plus a step, such as `install-plugin-list`. Reusing a label in one run overwrites its evidence.
- Make the edits a user makes in an editor with your file tools, at `$COPY/<path>`, exactly as the recipe gives them.
- The template ships with no plugins. A recipe that needs one starts from [add-plugin](./add-plugin.md)'s `add-plugin-manual` steps.
- Treat every command as literal. Keep the quoted names and flags unchanged.

## Proof and skip reporting

- The proof for a step is its evidence folder: the command, stdout, stderr and exit code.
- Capture the user action and the resulting state, not only the last message.
- Prove a mutation with a second, read-only view, such as `git log`, `claude plugin list --json` or a session's `init` event.
- Report the feature ID and labels with the evidence path.
- Report a path you couldn't reach with the command you tried and the unmet precondition. Never report a skipped entry point as verified through a different path.

## Feature entry contract

Each feature file starts with an H1 title and one paragraph describing the user-visible behavior. It then uses exactly four H2 sections in this order.

1. `Sub-features` lists short IDs with one line for each behavior.
2. `How to get to it (user POV)` lists every user entry point.
3. `Driving it with control-marketplace` starts with `Preconditions:` and uses labeled bullets that pair each user action with an exact command and observable result.
4. `Gotchas` lists traps that can waste or invalidate a verification run.

Keep implementation details out of the map. Name only user paths, stable handles, required state, commands and observable proof.

## Features

- [Customize the marketplace](./customize-marketplace.md) covers Quick Start step 3: renaming the marketplace and validating it.
- [Add a plugin](./add-plugin.md) covers CONTRIBUTING.md's examples, a hand-made plugin, registering it and the `plugin-dev` path.
- [Install a plugin](./install-plugin.md) covers adding the marketplace to Claude Code, installing a plugin and seeing it load in a session.
- [Pre-commit validation](./pre-commit-validation.md) covers the hook a session installs and the commits it refuses.
- [Commit rules](./commit-rules.md) covers commitlint's plugin scopes and the cross-plugin commit check.

## Not mapped yet

- Per-plugin releases. `release.yml` runs `semantic-release` on `main` with a `RELEASE_TOKEN` secret and calls `bin/release-bump.sh`. Only GitHub runs that job.
- The `validate.yml` job itself. The map drives the commands it runs, but only GitHub runs the job.
