# Click Clarity AI for Claude

Analyze your **ClickClarity** workspace in Claude. The plugin connects to the Meta Ads, Google Ads, Amazon Ads, GA4, Shopify and Change Intelligence data already linked to your workspace. It cannot edit your ad, analytics or store accounts.

## What's included

- One remote MCP server: `https://clickclarity.ai/api/plugin/mcp`
- Ten analysis skills, with their full instructions in [`skills/`](./skills/)

The plugin has no hooks, scripts, local servers or package installs. It does not ask for API keys and does not install other plugins.

| Skill                              | Use it for                                                        |
| ---------------------------------- | ----------------------------------------------------------------- |
| `ad-account-changes`               | What changed in Meta, Google Ads or Amazon Ads, and what followed |
| `amazon-ads-performance`           | Amazon Ads spend, sales, ACOS, ROAS and campaigns                 |
| `competitor-ad-research`           | Competitor ads in public ad libraries                             |
| `cross-platform-analysis`          | Comparing ads, site traffic and store results                     |
| `ga4-analysis`                     | Site traffic, channels and attribution gaps                       |
| `ga4-cross-platform-investigation` | Why a GA4 metric moved                                            |
| `landing-page-cro`                 | Landing page conversion reviews                                   |
| `marketing-audit`                  | Wasted spend and account health                                   |
| `meta-ads-diagnostic`              | Meta creative, hook rate, fatigue and targeting                   |
| `shopify-commerce-analysis`        | Store revenue, orders and products                                |

## Connect

You need a ClickClarity account with a workspace that has finished setup.

1. Install the plugin and connect the `clickclarity` server when Claude asks.
2. Sign in to ClickClarity, review the consent screen and choose a workspace.
3. Ask a question, such as "Which campaigns drove the most conversions last week?"

If a platform is not connected in ClickClarity, Claude works with the ones that are.

## Data and privacy

- **Where data goes:** the plugin connects Claude only to `clickclarity.ai`. When Claude uses a tool, it sends ClickClarity the tool name and inputs, such as dates, campaign IDs, or a URL or brand you asked about. ClickClarity gets the results from your connected platforms or the public page requested.
- **Sign-in:** OAuth. The plugin files contain no credentials.
- **Logs:** ClickClarity keeps limited request logs for up to 7 days and technical traces of tool calls, including returned records, for up to 30 days.
- **Workspace memory:** the server also has memory tools. Claude may save business context you state, such as a target CPA or reporting preference, to your ClickClarity workspace without asking each time. A saved item includes the fact and a short quote of your words for audit, and it can be used in later sessions for that workspace. You can tell Claude not to save anything, or ask it to forget an item.
- **Your chats:** ClickClarity does not receive your full Claude conversation, only what is sent in tool calls.

You can disconnect at any time in Claude. See the [Privacy Policy](https://clickclarity.ai/privacy) and [Terms](https://clickclarity.ai/terms).

## Support

[clickclarity.ai](https://clickclarity.ai) or support@clickclarity.ai
