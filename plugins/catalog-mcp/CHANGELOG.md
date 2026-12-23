# Changelog

All notable changes to the `catalog-mcp` plugin are recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the plugin uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-12-23

### Added

- README section on how to update the plugin, for users and maintainers.

## [0.1.1] - 2026-12-23

### Changed

- `offer-setup` no longer checks the app icon; the product card sets a default one.

## [0.1.0] - 2026-12-15

> Initial release: the `offer-setup` skill walks a developer from organization to a plan with prices that is active in the marketplace.

### Added

- `offer-setup` skill: organization, application, grant check, grant creation after a confirmation.
- Grant check ignores the `Developer test grant` and reuses one valid grant.
- Plan name, ways to buy and prices, then the product card in the marketplace after a confirmation.
- Final check that the plan and every offering are active in the channel.
- `macpaw` MCP server connection (MacPaw ID sign-in) in `.mcp.json`.
