# Connect Meta's official Ads MCP server to Claude (and keep it safe)

A step-by-step guide to connecting **Meta's own Ads MCP server** to Claude (claude.ai, Claude Desktop and Claude Code), so you can ask about your Facebook and Instagram ads in plain English.

> "Spend, leads and cost per lead by ad for the last 7 days."
> "Which ad has the best CTR in this ad set, and how does it compare to similar advertisers?"
> "What changed in this ad account yesterday?"

Unlike the Google Ads and GA4 guides, **there is nothing to host**. Meta runs the server. You only connect and set limits.

---

## What it is

- **Server URL:** `https://mcp.facebook.com/ads`
- **Run by Meta**, documented on Meta for Developers: [Ads MCP server overview](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview) and [Get started](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started).
- **You sign in with Facebook** (Facebook Login for Business). The AI then acts as you, with your access to ad accounts.
- **You don't need your own Meta developer app** for the standard sign-in. Meta's docs: "Owning a Meta app is not a prerequisite."

### What the tools cover (per Meta's docs)

| Area | Examples |
|---|---|
| Reporting | Spend, results, CTR, CPC, CPM, breakdowns, trends, industry benchmarks |
| Ad management | Create and edit campaigns, ad sets, ads, creatives, audiences |
| Catalogs | Product catalogs and sets |
| Signals and datasets | Pixel / dataset health |
| Help | Search Meta's Business Help Center |
| Experiments | A/B tests and conversion lift studies |
| Activity logs | Who changed what in the account |

**Important:** the same server can also **create and change** ads and budgets. Step 1 below is how you limit that.

## What you need

| Need | Notes |
|---|---|
| A Facebook login with access to the ad account | Ideally someone with full control of the business portfolio, so they can also set the rules in Step 1. |
| A Claude plan that allows custom connectors | Settings → Connectors → "Add custom connector". |
| The ad account ID | Ads Manager → account dropdown, the number after `act=` in the URL. |

Cost: Meta's pages don't list a price for the server; we were not charged anything to use it. Normal ad spend is unaffected.

---

## Step 1. Set limits first (recommended)

Before any AI can touch a live ad account, decide what it may do.

Meta lets a business set **rules** that deny specific AI actions per ad account. Meta's docs describe them as "the same controls shown on the ads MCP server page in Meta Business Suite settings".

1. Open **Meta Business Suite → Settings** for the business that owns the ad account.
2. Look for the **Ads MCP server** page. Check under **Integrations** first; Meta moves settings around, so use the Settings search if it isn't there.
3. Pick the ad account and deny the actions you don't want an AI doing. The actions Meta documents are:
   - `create_campaign`, `create_ad_set`, `create_ad`
   - `edit_budget` (with triggers such as a percentage change or an absolute maximum)
   - `edit_targeting`, `edit_creative`, `edit_status`
   - `all` (every agent action on that account)
4. For a reporting-only setup, deny everything that creates or edits.

> **Rollout note:** Meta says rules are in "limited availability". If you don't see the Ads MCP server page, your business isn't enrolled yet. You can still connect, but then the only protection is your own discipline: tell the AI to use read tools only, and review anything it proposes before it acts.
>
> Rules can also be managed through the API ([rules and best practices](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-rules-best-practices)).

## Step 2. Add the connector in Claude

**claude.ai / Claude Desktop**

1. claude.ai → **Settings → Connectors**.
2. If **Meta Ads** appears in the connector directory, use it. Otherwise click **Add custom connector**.
3. Name: `Meta Ads`. URL: `https://mcp.facebook.com/ads`.
4. Leave the advanced OAuth fields empty.
5. Click **Add**, then **Connect**.

**Claude Code only (no claude.ai account connector)**

Claude Code automatically picks up connectors from your claude.ai account. If you want to add it to Claude Code directly instead, Meta documents this command (it needs your own Meta app ID):

```bash
claude mcp add --transport http --client-id <META_APP_ID> meta-ads https://mcp.facebook.com/ads
```

## Step 3. Sign in with Facebook

1. The Facebook popup asks which **business** and **ad accounts** to share.
2. **Select only the ad accounts you want the AI to see.** Don't tick "all" if you manage client accounts that aren't part of this.
3. Approve.

Use a login that belongs to someone who's allowed to see this data. The AI acts with that person's access.

## Step 4. Test it

Ask Claude:

1. *"List my ad accounts."* Only the accounts you shared should appear.
2. *"Summarize the top-spending campaigns in `<AD_ACCOUNT_ID>` over the last 30 days."*
3. Check one number against Ads Manager (for example yesterday's spend for one campaign). Small differences usually come from time zone or attribution window.

---

## Good habits

- **Name the account every time** in your prompt ("ad account 1234..."). If your login sees several businesses, this prevents the AI reporting on the wrong one.
- **Ask for read-only work explicitly** ("look up", "report", "compare"), and have the AI show you a change before it makes one.
- **Changing a live ad resets its learning.** Editing creative, budget or targeting through any tool, AI or human, can restart Meta's learning phase. Batch changes and make them deliberately.
- **Leads:** Meta's docs don't list a tool for reading Instant Form lead details. Keep using your CRM, Sheets integration or Leads Center for lead names and phone numbers.
- **Check what changed:** the activity log tools tell you who edited what and when, which helps if something looks off.

## Revoke access

- **Remove the connector** in claude.ai → Settings → Connectors.
- **Remove the permission on Facebook:** Facebook **Settings & privacy → Settings → Business integrations** (or Apps and websites), find the Meta ads AI connector, remove it.
- **Lock it down without disconnecting:** set an `all` rule on the ad account in the Ads MCP server settings (Step 1).

Meta's pages don't document a dedicated "disconnect" flow, so check the Business integrations list after removing it.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Connector says it can't find ad accounts | You didn't select them in the Facebook popup. Disconnect and reconnect, and tick them. |
| Numbers differ from Ads Manager | Compare the same date range, time zone and attribution setting. |
| A rule doesn't seem to apply | Your business may not be enrolled in rules yet ("limited availability"). |
| Sign-in loops or fails | Try a browser without ad/tracking blockers, and make sure you're logged in to the right Facebook profile. |

## Credits

- Server and docs: Meta Platforms. This guide is unofficial and not affiliated with Meta.
- Guide: MIT.

Related guides:
- [Google Ads MCP, self-hosted](https://github.com/mehandi-gtm/google-ads-mcp-self-host)
- [GA4 MCP, self-hosted](https://github.com/mehandi-gtm/ga4-mcp-self-host)
