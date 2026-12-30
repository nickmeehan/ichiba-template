# Add a plugin

The user adds a plugin under `plugins/<name>/`, with a `.claude-plugin/plugin.json` and at least one component. They list it in `.claude-plugin/marketplace.json` and validate both, following CONTRIBUTING.md.

## Sub-features

- `add-plugin-docs` follows CONTRIBUTING.md's manifest examples as written.
- `add-plugin-manual` adds a schema-correct plugin with one skill, registers it and commits it.
- `add-plugin-plugin-dev` creates a plugin with `/plugin-dev:create-plugin`.

## How to get to it (user POV)

- CONTRIBUTING.md Option 2, Manual Creation: create the folder and `plugin.json`, add a component, then update the marketplace manifest.
- CONTRIBUTING.md's Plugin Manifest Example and Option 1 step 4: the JSON a user copies.
- README Quick Start step 4 and CONTRIBUTING.md Option 1: run `/plugin-dev:create-plugin <description>` in an interactive Claude Code session in the repo.
- Validate with `claude plugin validate .` and `claude plugin validate plugins/<name>` (CLAUDE.md, Schema Validation).

## Driving it with control-marketplace

Preconditions:

- Baseline state, with `customize-rename` done if [install-plugin](./install-plugin.md) comes next.
- `plugins/` has no `hello-marketplace` folder.

- **Docs example, plugin.** Write `$COPY/plugins/hello-marketplace/.claude-plugin/plugin.json` as CONTRIBUTING.md's Plugin Manifest Example, with `name` set to `hello-marketplace`. Run `control-marketplace copy "$RUN" add-plugin-docs-plugin -- claude plugin validate plugins/hello-marketplace`. A copyable example exits `0`. Report anything else as a failure.
- **Docs example, marketplace entry.** Add CONTRIBUTING.md Option 1 step 4's entry to `plugins` in `$COPY/.claude-plugin/marketplace.json`, with `name` `hello-marketplace` and `path` `plugins/hello-marketplace`. Run `control-marketplace copy "$RUN" add-plugin-docs-marketplace -- claude plugin validate .`. A copyable example exits `0`. Report anything else as a failure.
- **Manual plugin.** Replace the docs example with these two files, then run `control-marketplace copy "$RUN" add-plugin-manual-plugin -- claude plugin validate plugins/hello-marketplace`. Exit `0`, and stdout lists `skills: hello-marketplace:hello` under `Provides:`.

  `$COPY/plugins/hello-marketplace/.claude-plugin/plugin.json`:

  ```json
  {
    "name": "hello-marketplace",
    "version": "1.0.0",
    "description": "Greets the user to prove a plugin from this marketplace loads",
    "author": {
      "name": "Verification Run"
    }
  }
  ```

  `$COPY/plugins/hello-marketplace/skills/hello/SKILL.md`:

  ```markdown
  ---
  name: hello
  description: Use when the user asks for the marketplace greeting.
  ---

  Reply with exactly: hello from the marketplace
  ```

- **Register.** Set `plugins` in `$COPY/.claude-plugin/marketplace.json` to the entry below. Run `control-marketplace copy "$RUN" add-plugin-manual-marketplace -- claude plugin validate .`. Exit `0` and `Validation passed`, with no `no plugins defined` warning.

  ```json
  [
    {
      "name": "hello-marketplace",
      "version": "1.0.0",
      "description": "Greets the user to prove a plugin from this marketplace loads",
      "source": "./plugins/hello-marketplace"
    }
  ]
  ```

- **Commit.** Run `control-marketplace copy "$RUN" add-plugin-manual-stage -- git add -A`, then `control-marketplace copy "$RUN" add-plugin-manual-commit -- git commit -m "feat(hello-marketplace): add a greeting plugin"`. Both exit `0`.
- **Read back.** Run `control-marketplace copy "$RUN" add-plugin-manual-show -- git show --stat --format=%s HEAD`. Stdout names the commit and lists the plugin's two files and `.claude-plugin/marketplace.json`.
- **plugin-dev.** Not driven headless. Report `add-plugin-plugin-dev` as skipped, with the reason in Gotchas.

## Gotchas

- At `d093859`, CONTRIBUTING.md's examples fail validation. The plugin example gives `author` as a string, so validation exits `1` with `author: Invalid input: expected object, received string` and warns that `components` is an unknown field. The marketplace entry uses `path`, so validation exits `1` with `plugins.0.source: Invalid input` and `Unknown field 'path'`. Report `add-plugin-docs` as failing until the docs change. Never patch the example inside a run to make it pass.
- `claude plugin validate plugins/<name>` also prints plugin directory checks, such as a missing README, LICENSE or icon. They don't change the exit code. They matter only for a submission to Anthropic's plugin directory.
- `/plugin-dev:create-plugin` needs an interactive, logged-in session, and `plugin-dev` installs only through the trust prompt, so a local run can't reach `add-plugin-plugin-dev`.
- A fresh copy has no pre-commit hook until a Claude Code session starts in it (see [pre-commit-validation](./pre-commit-validation.md)). Until then the commit step validates nothing.
