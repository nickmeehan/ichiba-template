# Install a plugin

The user adds their marketplace to Claude Code and installs one of its plugins. The plugin's skills then load in their next session.

## Sub-features

- `install-marketplace-add` adds the marketplace under the name in its manifest.
- `install-plugin` installs `<plugin>@<marketplace>` and enables it.
- `install-details` shows the installed plugin's components.
- `install-loads` lists the plugin and its skill in a new session.

## How to get to it (user POV)

- Run `claude plugin marketplace add <owner>/<repo>` in a terminal, or `/plugin marketplace add <owner>/<repo>` in a session (the form CONTRIBUTING.md Option 1 shows).
- Run `claude plugin install <plugin>@<marketplace>`, or `/plugin install <plugin>@<marketplace>` in a session.
- Run `/plugin install <plugin> --marketplace <owner>/<repo>`, the one-step line that `claude plugin validate .` advises adding to the README.
- Declare the marketplace in a consuming project's `.claude/settings.json` under `extraKnownMarketplaces`, and the plugin under `enabledPlugins` (CLAUDE.md, first line).

## Driving it with control-marketplace

Preconditions:

- `customize-rename` and `add-plugin-manual` are done in this run. The copy's marketplace is `verify-marketplace`, and it lists a committed `hello-marketplace`.
- `control-marketplace doctor "$RUN"` says the isolated config knows marketplaces `[]`.

- **Add marketplace.** Run `control-marketplace consumer "$RUN" install-marketplace-add -- claude plugin marketplace add "$COPY" --json`. Exit `0`, and stdout has `"outcome":"ok"` and `"marketplace":"verify-marketplace"`.
- **Install.** Run `control-marketplace consumer "$RUN" install-plugin -- claude plugin install hello-marketplace@verify-marketplace --json`. Exit `0`, and stdout has `"outcome":"ok"` and `"scope":"user"`.
- **Read back.** Run `control-marketplace consumer "$RUN" install-plugin-list -- claude plugin list --json`. One entry has `"id": "hello-marketplace@verify-marketplace"`, `"enabled": true` and `"version": "1.0.0"`, and its `installPath` sits under the run's `config/`.
- **Details.** Run `control-marketplace consumer "$RUN" install-details -- claude plugin details hello-marketplace@verify-marketplace`. Exit `0`, and the component inventory shows `Skills (1)  hello`.
- **Loads in a session.** Run `control-marketplace consumer "$RUN" install-loads -- claude -p --model haiku --max-turns 1 --output-format stream-json --verbose "/hello-marketplace:hello"`. The first stdout line is the `init` event. Its `plugins` include `"source":"hello-marketplace@verify-marketplace"` and its `skills` include `hello-marketplace:hello`. With no login, the run then ends with `Not logged in` and exit `1`.
- **Assert the load.** Run `control-marketplace consumer "$RUN" install-loads-assert -- jq -ec 'select(.subtype == "init") | {plugin: [.plugins[] | select(.source == "hello-marketplace@verify-marketplace")], skill: [.skills[] | select(. == "hello-marketplace:hello")]} | select((.plugin | length) == 1 and (.skill | length) == 1)' "$EVIDENCE/install-loads/stdout"`. Exit `0`, and stdout prints the plugin and the skill.
- **Isolation.** Run `control-marketplace doctor "$RUN"`. The real config line still says `ok`, and the isolated config knows `["verify-marketplace"]`.

## Gotchas

- A folder source is read in place, so an uncommitted plugin installs here though it wouldn't from GitHub. Commit before adding the marketplace, as `add-plugin-manual` does.
- Exit `1` with `Not logged in` is the expected end of `claude -p` in the isolated config. Judge the `init` line. If the environment carries a login, the turn runs too, at the cost of one short haiku reply.
- Run the session in the consumer, not the copy. In the copy it also loads the template's own `.claude/settings.json` and runs its SessionStart hook.
- The `/plugin` slash commands need an interactive session, and the `extraKnownMarketplaces` entry point works only through its trust prompt. `claude -p` runs neither. The `owner/repo` forms need the marketplace on GitHub. Report all of them as unverified in a local run.
