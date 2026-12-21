# developer-ai-plugins

Claude Code plugins, skills and MCP integrations for developers who build on the MacPaw platform.

## Install

```
/plugin marketplace add MacPaw/developer-ai-plugins
/plugin install <plugin-name>@macpaw-developer
```

Restart the session after installing a plugin that ships an MCP server, then run `/mcp` and sign in.

## Plugins

| Plugin | What it does |
|---|---|
| _none yet_ | |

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
