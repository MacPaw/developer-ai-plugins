# developer-ai-plugins

Claude Code plugins, skills and MCP integrations for developers who build on the MacPaw platform.

## Quick start: put your app on sale

The `catalog-mcp` plugin guides you through putting your app on sale on the MacPaw platform from Claude Code: choose your app, choose the plans (1 to 5 Macs), set the prices, and check that everything is active.

**You need**

- [Claude Code](https://claude.com/claude-code).
- A MacPaw ID account that is a member of your organization.
- An active app with a short description and an icon, set in the Developer Portal.
- For paid prices, a finished Stripe onboarding in your Developer Portal account.

**1. Install** (once). In Claude Code, run:

```
/plugin marketplace add MacPaw/developer-ai-plugins
/plugin install catalog-mcp@macpaw-developer
```

Then restart Claude Code. The same in a terminal, in one line:

```bash
claude plugin marketplace add MacPaw/developer-ai-plugins && claude plugin install catalog-mcp@macpaw-developer
```

**2. Sign in** (once). Run `/mcp`, select the `macpaw` server that belongs to `catalog-mcp`, and sign in with MacPaw ID. If the server is not listed, or sign-in fails, see [Troubleshooting](plugins/catalog-mcp/README.md#troubleshooting).

**3. Run it.** Run `/catalog-mcp:offer-setup`. You pick from lists, and you see a summary before anything is created. To only look at your app, without changing anything, run `/catalog-mcp:offer-setup status`.

> **Before you confirm:** the plans and prices you confirm are created for real. They go on sale in the marketplace at once, and this plugin cannot change or delete them. To change or remove something later, contact MacPaw developer support.

## Install any plugin

```
/plugin marketplace add MacPaw/developer-ai-plugins
/plugin install <plugin-name>@macpaw-developer
```

Restart the session after installing a plugin that ships an MCP server, then run `/mcp` and sign in.

## Plugins

| Plugin | What it does |
|---|---|
| [`catalog-mcp`](plugins/catalog-mcp) | Put a single app on sale: choose the plans (1 to 5 Macs), set the prices and check that they are active in the marketplace. Run `/catalog-mcp:offer-setup`. |

## Layout

```
.claude-plugin/marketplace.json     marketplace manifest
plugins/<name>/
  .claude-plugin/plugin.json        plugin manifest
  .mcp.json                         MCP servers, if any
  skills/<skill>/SKILL.md           one folder per skill
  README.md
  CHANGELOG.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

Report vulnerabilities as described in the [MacPaw security policy](https://github.com/MacPaw/.github/blob/main/SECURITY.md). Do not open a public issue for them.

## License

[Apache-2.0](LICENSE)
