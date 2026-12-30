---
name: verify-ichiba-template
description: Drive ichiba-template, the Claude Code plugin marketplace template, the way its user does. Copy it as "Use this template" would, follow the Quick Start, validate the manifests, add the marketplace to an isolated Claude Code, install a plugin and watch it load. Use to prove that a change to this repo's manifests, bin/ scripts, git hooks, .claude/settings.json or user-facing docs works, or when asked to verify the template.
---

# Verify ichiba-template

A user of this repo clicks **Use this template** and edits `.claude-plugin/marketplace.json`. Then they add a plugin under `plugins/`, add the marketplace to Claude Code and install the plugin. Verification walks that path on a scratch copy with the `claude` CLI, and never touches the real Claude config.

Surface: the `claude` CLI against a repo made from the template. That means `claude plugin validate`, `claude plugin marketplace add`, `claude plugin install`, `claude plugin details` and a one-shot `claude -p` session, plus the repo's `bin/` scripts, git hook and `pnpm` tooling. Not driven: the GitHub Actions jobs and the interactive `/plugin` UI.

This skill is for maintaining this repo. A marketplace made from the template deletes it (see the README's Customization Checklist).

## Launch

From this repo's checkout:

```bash
.claude/skills/verify-ichiba-template/control-marketplace launch
```

It prints `run:`, `copy:`, `consumer:`, `config:` and `evidence:` lines. The run lives in `$TMPDIR/ichiba-template-verify-<run>/`:

- `copy/` holds the tree of this repo's `HEAD`, in a new git repo with one `Initial commit`. That is what **Use this template** gives a user. Uncommitted changes are left out, and launch warns when there are any, so commit first.
- `consumer/` is an empty folder. It stands in for another project where the user installs plugins.
- `config/` is the `CLAUDE_CONFIG_DIR` that every driven command gets, so marketplaces and plugins land there.

Ready means launch printed `run: <id>` and exited `0`. Nothing stays running: every command is a short CLI run. Two runs can work side by side, because each has its own copy, config and evidence.

## Doctor

```bash
.claude/skills/verify-ichiba-template/control-marketplace doctor <run>
```

Doctor runs `claude` with the run's config, and changes nothing but the bookkeeping `claude` keeps there. Every line must start with `ok`. Doctor checks that the run's folders exist, that `claude` is on PATH and that the copy was made from the template's current `HEAD`. It checks that the copy's marketplace manifest parses and that the real Claude config doesn't know this run. It also names the marketplaces the isolated config has. A `FAIL` on the revision line means the template moved since launch, so launch a new run. Run doctor first, and again whenever anything looks off.

## Drive

```bash
.claude/skills/verify-ichiba-template/control-marketplace copy <run> <label> -- <command...>
.claude/skills/verify-ichiba-template/control-marketplace consumer <run> <label> -- <command...>
```

`copy` runs the command in the copy, as the user does in their new marketplace repo. `consumer` runs it in the consumer folder, as the user does in a project that installs plugins. Both set `CLAUDE_CONFIG_DIR` to the run's config, print the output, record it as evidence and exit with the command's code. Make the edits a user makes in an editor with your file tools, directly under the `copy:` path. Then drive the command that observes them.

The recipes are in the feature map. Read [features/README.md](features/README.md), then the feature's own file.

## Evidence

Each drive writes `$TMPDIR/ichiba-template-verify-evidence/<run>/<label>/`, holding `command` (folder, `CLAUDE_CONFIG_DIR` and exact command, safe to rerun), `stdout`, `stderr` and `exit`. The run's `template-revision` file there names the commit that was verified.

- Walk the user's path: the CLI commands and files a user touches. Never edit Claude Code's own files under `config/` by hand.
- Capture the action and the resulting state. An install is proved by `claude plugin list --json` and by a session that loads the plugin, not by the install message.
- Check side effects. A refused commit leaves `git log` unchanged. An install writes only the run's config, and doctor still says the real config doesn't know the run.
- `claude -p` has no login in the isolated config. It prints its `init` event, which lists the loaded plugins and skills, then stops with `Not logged in` and exit `1`. Its last line, the `result` event, has `"api_error":"no_credential"` and `"total_cost_usd":0`, which shows no model turn ran. The `init` line proves the plugin loads. Never copy credentials into the run's config to get past it.

## Cleanup

```bash
.claude/skills/verify-ichiba-template/control-marketplace cleanup <run>
```

It removes `$TMPDIR/ichiba-template-verify-<run>/`, which holds the copy, consumer and config. It keeps the evidence folder and lists it. Clean up after every run, failed ones too. Nothing runs in the background. If a `claude -p` you started hangs, stop it by its PID, never by name.

## Stand-in versus the real target

A run here stands in for a user on GitHub. These steps differ, and they stay unverified until a run on a real repo made from the template covers them:

- `git archive HEAD` into a new repo stands in for **Use this template**. Launch gives that repo a local git `user.name` and `user.email`, where a user commits as themselves.
- The run's config has no login, so a session proves a plugin loads, not that its skill does what it says. A logged-in user's session also runs the turn.
- On GitHub, `claude plugin marketplace add <owner>/<repo>` clones the repo. Here the marketplace is added from the copy's folder, which is read in place, uncommitted files included.
- The template's `.claude/settings.json` declares the `ichiba` and `claude-plugins-official` marketplaces and enables `plugin-dev`. Claude Code offers those only through the interactive trust prompt, so a `claude -p` run never installs them.
- `validate.yml` and `release.yml` run only on GitHub. Here only the commands and scripts they call run.

## Helpers

- `control-marketplace`, in this folder and executable: `launch`, `doctor <run>`, `copy <run> <label> -- <command...>`, `consumer <run> <label> -- <command...>` and `cleanup <run>`. It needs `bash`, `git`, `jq` and `claude` on PATH.
