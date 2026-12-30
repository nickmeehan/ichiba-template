# Pre-commit validation

When a Claude Code session starts in the repo, the template's `.claude/settings.json` runs `./bin/install-hooks.sh`. That installs a git pre-commit hook. The hook runs `claude plugin validate` whenever a staged change touches a manifest, `hooks.json` or a `SKILL.md`, and it refuses the commit when validation fails.

## Sub-features

- `precommit-install` installs `.git/hooks/pre-commit` by hand, or when a session starts in the repo.
- `precommit-block` refuses a commit whose staged plugin manifest is invalid.
- `precommit-pass` lets a commit with valid manifests through.

## How to get to it (user POV)

- Open Claude Code in the new repo. Its SessionStart hook runs `./bin/install-hooks.sh` (README, What's Included).
- Run `bin/install-hooks.sh` by hand.
- Run `git commit` with a staged `plugin.json`, `marketplace.json`, `hooks.json` or `SKILL.md`.

## Driving it with control-marketplace

Preconditions:

- `add-plugin-manual` is done in this run, so the copy has a committed `hello-marketplace`.
- No session has started in the copy yet, so it has no pre-commit hook.

- **Install by hand.** Run `control-marketplace copy "$RUN" precommit-install-manual -- ./bin/install-hooks.sh`, then `control-marketplace copy "$RUN" precommit-install-manual-check -- test -x .git/hooks/pre-commit`. Both exit `0`. Then run `control-marketplace copy "$RUN" precommit-install-reset -- rm .git/hooks/pre-commit`, so the next step starts with no hook.
- **Install by session.** Start a session in the copy. Run `control-marketplace copy "$RUN" precommit-install-session -- claude -p --model haiku --max-turns 1 --output-format stream-json --verbose "hi"`. Stdout has a `hook_response` event with `"hook_name":"SessionStart:startup"` and `"exit_code":0`. With no login the run ends `Not logged in` with exit `1`.
- **Hook present.** Run `control-marketplace copy "$RUN" precommit-install-check -- test -x .git/hooks/pre-commit`. Exit `0`.
- **Break and stage.** In `$COPY/plugins/hello-marketplace/.claude-plugin/plugin.json`, set `author` to the string `"Your Name"`. Run `control-marketplace copy "$RUN" precommit-block-stage -- git add -A`.
- **Refused.** Run `control-marketplace copy "$RUN" precommit-block-commit -- git commit -m "fix(hello-marketplace): change the author"`. Exit `1`, and stderr has `author: Invalid input: expected object, received string` and `Validation failed`.
- **Log unchanged.** Run `control-marketplace copy "$RUN" precommit-block-log -- git log --oneline`. `HEAD` is still `feat(hello-marketplace): add a greeting plugin`.
- **Fix and pass.** Set `author` to `{"name": "Verification Owner"}`. Run `control-marketplace copy "$RUN" precommit-pass-stage -- git add -A`, then `control-marketplace copy "$RUN" precommit-pass-commit -- git commit -m "fix(hello-marketplace): change the author"`. Exit `0`, and stderr has `Validation passed`.
- **Read back.** Run `control-marketplace copy "$RUN" precommit-pass-log -- git log --oneline`. `HEAD` is `fix(hello-marketplace): change the author`.

## Gotchas

- Git sends hook output to stderr, so look for the validation report there, not in stdout.
- The hook exits `0` without validating when `claude` isn't on PATH. A commit that passes in a bare shell proves nothing.
- The hook validates only when a staged path matches. A commit that touches only a plugin's README skips validation.
