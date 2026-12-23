# catalog-mcp

Walks a MacPaw developer through putting a single app on sale with the MacPaw MCP
server: pick the organization and the application, choose the plans (1 to 5 Macs, one
plan for each number), set the prices, and check that they are active in the marketplace.
The grants the plans need are created for the developer.

## What it does

- **Skill `offer-setup`** (run it with `/catalog-mcp:offer-setup`):
  1. lists the developer's organizations (`account_list_my_organizations`) and picks the
     only one automatically, or asks;
  2. lists the active applications of the organization
     (`inventory_list_organization_applications`) and picks the only one automatically,
     or asks; a companion application is refused in favour of its main application, and an
     application with no short description is refused before anything is created;
  3. reads the grants of the application (`entitlement_search_grants`; a grant named
     `Developer test grant` is test data and is ignored) and asks for the license type
     (`per_device` or `per_user`) and the numbers of Macs, 1 to 5, several allowed. One
     plan is made for each number and is named after it: `1 Mac`, `2 Macs`, ...;
  4. asks for the ways to buy (monthly, every 3 months, every 6 months or yearly subscription,
     one-time purchase, or free), the 7-day free trial of each subscription and the price of each way for each
     plan in US dollars. A trial makes two offerings of the same price, with and without
     the trial. A plan is paid or free, never both. It shows that the developer receives
     85% of a subscription and 75% of a one-time purchase, and that prices include VAT. After
     one confirmation it creates the missing grants with their items
     (`entitlement_create_application_grant`), reads them back, and creates the product
     card in the `marketplace` channel (`catalog_create_product_card`);
  5. reads the card (`catalog_get_product_card`) until the plan and every offering the
     developer asked for are active in the channel. Only then is the setup done.
- **MCP server `macpaw`** in `.mcp.json`: `https://api.macpaw.com/mcp`, OAuth client
  `mcp-developer`, callback port 8787. The developer signs in with MacPaw ID.

The skill is manual (`disable-model-invocation`): it writes data, so it never starts on
its own.

## Not in this version

One license type per run, at most 20 offerings per product card, USD prices from 4.99 to 1000, the
`marketplace` channel only, and no editing or deleting of a grant, plan or price. For
those, contact MacPaw developer support.

## Installation

```bash
/plugin marketplace add MacPaw/developer-ai-plugins
/plugin install catalog-mcp@macpaw-developer
```

Restart the session, run `/mcp`, select the `macpaw` server and sign in with MacPaw ID.
Then run `/catalog-mcp:offer-setup`, or `/catalog-mcp:offer-setup status` to only look (nothing is written).

You need a MacPaw ID account that is a member of your organization, an active app with a short
description, and, for paid prices, a finished Stripe onboarding. The plans and prices you
confirm go on sale at once and cannot be changed or deleted with this plugin.

If you already added the server yourself with `claude mcp add ... macpaw`, the plugin
adds a second connection to the same URL. Remove the manual one with
`claude mcp remove macpaw` to keep only one.

## Updating

A new version reaches you only after it is merged to `main`, which bumps `version` in the
plugin manifest. To pick it up:

```bash
/plugin marketplace update macpaw-developer
/plugin update catalog-mcp@macpaw-developer
```

Then restart the session (or run `/reload-plugins`) so the new `offer-setup` skill loads.
If `/plugin` shows no update, the new version is not merged yet. Check `CHANGELOG.md` for
the latest released version.

### For maintainers: releasing a change

- Edit the plugin, then bump `version` in `.claude-plugin/plugin.json` and add an entry at
  the top of `CHANGELOG.md`. Without a version bump, users do not get the change.
- Run `claude plugin validate` on the plugin and on the marketplace.
- Merge the pull request. Users can then update as above.

## Troubleshooting

**The `macpaw` server of the plugin is not listed in `/mcp`, or sign-in fails.** Restart the
session first. If it still fails, add the server by hand:

```bash
claude mcp add --transport http --client-id mcp-developer --callback-port 8787 macpaw https://api.macpaw.com/mcp
```

Then run `/mcp`, select `macpaw` and sign in with MacPaw ID. The skill finds its tools by
the last part of their names, so it works with this server too.

- Use one `macpaw` server only. If the plugin's server works later, remove the manual one with
  `claude mcp remove macpaw`. If you keep the manual one, disable the plugin's copy in `/mcp`.
- The sign-in uses port 8787 on your machine. If another program uses it, close that program
  and try again.
- If the skill says it cannot reach the MacPaw server, the tools are missing: the server is not
  signed in. Sign in with `/mcp` and run the skill again.

## Limits and safety

- Every write needs one yes from the developer first. The summary names each grant that
  will be created. The product card is sent once and never re-sent with other values.
- The MCP server does not validate arguments, so the skill checks the licensing model, the
  slots, the offerings and the prices before it calls a tool. The service still has the
  final word.
- A repeated run is safe. A grant that already matches a plan is reused, and an app that
  already has a product is checked instead of created again.
- Results with a `4xx` status come back as normal tool results; the skill reads the status
  and does not treat them as success.
