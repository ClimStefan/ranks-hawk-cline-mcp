# Ranks Hawk — MCP server for Cline

Competitor SEO intelligence for Cline: find keyword opportunities, content gaps, and backlink
targets against the competitors you track in Ranks Hawk.

## Install

Add this to your Cline MCP settings (`cline mcp` → add server, or edit the settings file
directly):

```json
{
  "mcpServers": {
    "ranks-hawk": {
      "type": "streamableHttp",
      "url": "https://www.rankshawk.com/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

On first use of a Ranks Hawk tool, Cline opens a browser to sign in to your Ranks Hawk account
(OAuth) — no API key or token to paste. You can also trigger this manually: `cline mcp authorize
ranks-hawk`.

## What it does

Ask Cline for your weekly SEO digest, your next content target, a backlink outreach list, a
content decay audit, or a deep-dive on a named competitor — Ranks Hawk's tools chain in the right
order and tell you what's worth acting on.

Tools include: keyword opportunities (tagged Gap/Beatable), content opportunities grouped by the
competitor page that actually ranks, broken-backlink prospecting, AI Mentions (where ChatGPT or
Google AI Overviews cite a competitor instead of you), weekly rank-change tracking, and daily
new-page detection.

## Data

This server is read-only and scoped to your own signed-in Ranks Hawk account — nothing is ever
written back, and no other account's data is reachable. See the
[privacy policy](https://www.rankshawk.com/privacy) for what Ranks Hawk itself collects.

Full docs: https://www.rankshawk.com/docs/claude
