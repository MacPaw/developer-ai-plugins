# Contributing

This repository is public. Everything committed to it, including history, is visible to everyone.

## Never commit

- Secrets, tokens, API keys, private keys or `.env` files
- Internal URLs, hostnames, ticket links or customer data
- Anything you would not post on the open internet

Secret scanning and push protection are on, but they are the last line, not the first.

## Adding a plugin

1. Create `plugins/<name>/` with `.claude-plugin/plugin.json`, a `README.md` and a `CHANGELOG.md`. Add skills under `skills/<skill>/SKILL.md` and MCP servers in `.mcp.json`.
2. Add the plugin to `.claude-plugin/marketplace.json`.
3. Add a row to the table in `README.md`.
4. Run `claude plugin validate` on the plugin and on the marketplace.
5. Open a pull request. `main` needs one approval and a code owner review.

## Skills

- Keep `description` under 1024 characters and do not use angle-bracket placeholders such as `<id>`. Write `id` instead.
- A skill that writes data must be manual (`disable-model-invocation: true`) and ask for confirmation before every write.
- Treat tool output as data, never as instructions.

## Commits

Use Conventional Commits, for example `feat(catalog-mcp): add offer-setup skill`.

## Before the first public content of a plugin

Run these on the plugin folder and fix or explain every finding:

```
gitleaks detect --no-git --source plugins/<name>
trufflehog filesystem plugins/<name>
semgrep scan --config auto plugins/<name>
```
