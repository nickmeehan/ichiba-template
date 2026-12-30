# Customize the marketplace

In Quick Start step 3, the user gives the marketplace their own name, owner and description in `.claude-plugin/marketplace.json`. Then `claude plugin validate .` confirms the manifest before anyone adds the marketplace.

## Sub-features

- `customize-fresh` validates the untouched template manifest.
- `customize-rename` validates the manifest after the user renames it, and the new values read back.
- `customize-invalid` names the broken field when the manifest is wrong.

## How to get to it (user POV)

- Edit `.claude-plugin/marketplace.json` in the new repo (README Quick Start step 3 and the Customization Checklist).
- Run `claude plugin validate .` at the repo root (CLAUDE.md, Schema Validation).

## Driving it with control-marketplace

Preconditions:

- Baseline state: the copy's manifest is untouched.

- **Fresh template.** Validate before editing. Run `control-marketplace copy "$RUN" customize-fresh-validate -- claude plugin validate .`. Exit `0`, with the warning `Marketplace has no plugins defined` and `Validation passed with warnings`.
- **Rename.** In `$COPY/.claude-plugin/marketplace.json`, set `name` to `verify-marketplace`, `owner.name` to `verify-owner` and `description` to `A scratch marketplace made from the template by a verification run`. Run `control-marketplace copy "$RUN" customize-rename-validate -- claude plugin validate .`. Exit `0` and `Validation passed with warnings`.
- **Read back.** Run `control-marketplace copy "$RUN" customize-rename-read -- jq -c '{name, owner, description}' .claude-plugin/marketplace.json`. Stdout shows the three new values.
- **Broken manifest.** Delete the `owner` key. Run `control-marketplace copy "$RUN" customize-invalid-validate -- claude plugin validate .`. Exit `1`, with an error that names `owner` and `Validation failed`. Then put `owner` back as `{"name": "verify-owner"}`.

## Gotchas

- Claude Code takes the marketplace's id from the manifest's `name`, not from the folder or repo name. Users install `<plugin>@<name>`, so a later rename changes every install id.
- The fresh template's `no plugins defined` warning is expected, and the exit code stays `0`. `--strict` turns warnings into failures, so never add it to this journey.
