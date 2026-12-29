# Antigravity Resets — Read-Only Remote MCP Server

[![Antigravity Resets](https://antigravityreset.online/api/badge.svg)](https://antigravityreset.online/)
[![Antigravity Resets MCP Connector](https://glama.ai/mcp/connectors/online.antigravityreset/antigravity-resets/badges/score.svg)](https://glama.ai/mcp/connectors/online.antigravityreset/antigravity-resets)

Read-only verified facts about Google Antigravity global quota resets, dated X announcement history (21 verified events since May 2026, including the Dec 28 year-end Neon & Helium reset and Dec 24 holiday reset with unchanged weekly refresh clocks), and official limit rules, served by [Antigravity Resets](https://antigravityreset.online/) over the Model Context Protocol (MCP).

- **Endpoint:** `https://antigravityreset.online/mcp`
- **Transport:** Streamable HTTP, JSON-RPC 2.0 (`2025-06-18` / `2025-03-26`). `POST` only (`GET` returns HTTP `405`).
- **Authentication:** None. No API key, no sign-up, no Google account access.
- **License & Attribution:** Open dataset under CC BY 4.0 — credit [antigravityreset.online](https://antigravityreset.online/).
- **Verified Registries:** [Official MCP Registry (`online.antigravityreset/antigravity-resets`)](https://registry.modelcontextprotocol.io/v0.1/servers?search=online.antigravityreset) · [Glama Verified Connector](https://glama.ai/mcp/connectors/online.antigravityreset/antigravity-resets)
- **Discovery & Docs:** [Web Tracker](https://antigravityreset.online/) · [Timeline](https://antigravityreset.online/timeline/) · [Limits & 146h Fixes](https://antigravityreset.online/limits/) · [Mobile App Quota](https://antigravityreset.online/mobile-app/) · [Region & Payment Fix](https://antigravityreset.online/region-error/) · [Developers API & MCP Hub](https://antigravityreset.online/developers/) · [Live SVG Badge](https://antigravityreset.online/api/badge.svg) · [MCP Server Card](https://antigravityreset.online/.well-known/mcp/server-card.json) · [llms.txt](https://antigravityreset.online/llms.txt) · [JSON API](https://antigravityreset.online/api/latest.json)

This repository holds client setup snippets and directory manifests for the hosted remote MCP server. Nothing needs to be installed or run locally.

> Independent community project, not affiliated with Google. "Google", "Antigravity", and "Gemini" are trademarks of Google LLC.

## Tools

All three tools are strictly read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`) and read the same verified dataset as the public JSON API at `antigravityreset.online`.

| Tool | Description | Arguments |
|---|---|---|
| `get_latest_reset` | Latest verified global quota reset announced on X (`@_mohansolo` / team), elapsed days since that reset, active watch banner (if any), and historical cadence stats. Does not predict future resets. | `locale` (`en` \| `zh` \| `ja` \| `ko`, default `en`) |
| `get_reset_timeline` | Verified global reset history since May 2026, newest first, each entry linked to its primary X announcement URL and interval gap. | `model`, `reason`, `from` (`YYYY-MM-DD`), `to` (`YYYY-MM-DD`), `limit` (`1–50`, default `10`), `locale` |
| `get_quota_rules` | Verified Google Antigravity Free / AI Pro / AI Ultra refresh rules, 5-hour vs 7-day weekly cap mechanics, Gemini CLI shared quota pool, and stuck-quota / Reset Onboarding fixes. | `locale` (`en` \| `zh` \| `ja` \| `ko`, default `en`) |

## Example Prompts

- "When was the last verified Google Antigravity global quota reset, and what is the X source link?"
- "List recent Google Antigravity Gemini quota resets from November 2026."
- "Why did my Antigravity quota timer jump from 5 hours to 6 days, and how do I verify `/usage`?"
- "Does Gemini CLI share the same quota pool as Google Antigravity?"

## Client Setup

### Claude Code

```bash
claude mcp add --transport http antigravity-resets https://antigravityreset.online/mcp
```

### `.mcp.json` (Claude Code / Cursor / Compatible Clients)

```json
{
  "mcpServers": {
    "antigravity-resets": {
      "type": "http",
      "url": "https://antigravityreset.online/mcp"
    }
  }
}
```

### Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.antigravity-resets]
url = "https://antigravityreset.online/mcp"
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "antigravity-resets": {
      "type": "http",
      "url": "https://antigravityreset.online/mcp"
    }
  }
}
```

### Quick `curl` Smoke Test

```bash
curl -sS -X POST https://antigravityreset.online/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_latest_reset","arguments":{"locale":"en"}}}'
```

## Public Data Feeds & Live README Badge

If you prefer plain HTTP without MCP:

- Latest status JSON: `https://antigravityreset.online/api/latest.json`
- Full timeline JSON: `https://antigravityreset.online/api/timeline.json` (also at `/api/resets.json`)
- Developers Hub: `https://antigravityreset.online/developers/`
- Flat CSV (CC BY 4.0): `https://antigravityreset.online/data/antigravity-resets.csv`
- Live SVG Status Badge: `https://antigravityreset.online/api/badge.svg`
- Atom feed: `https://antigravityreset.online/feed.xml`
- Multi-language Web Tracker: [English](https://antigravityreset.online/) · [中文](https://antigravityreset.online/zh/) · [日本語](https://antigravityreset.online/ja/) · [한국어](https://antigravityreset.online/ko/)

Embed the live status badge in any GitHub README:

```markdown
[![Antigravity Reset](https://antigravityreset.online/api/badge.svg)](https://antigravityreset.online)
```

## Recent Verified Global Resets (Primary X Sources)

Full 21-event verified ledger with interval analytics is maintained daily at [antigravityreset.online/timeline](https://antigravityreset.online/timeline/) (CC BY 4.0):

| Date (UTC) | Announced By | Models | Summary | Source |
|---|---|---|---|---|
| `2026-12-28 21:11` | `@_mohansolo` | Gemini, Neon, Helium | Year-end global Gemini quota reset for all Antigravity users (3.9 days after Dec 24), keeping weekly refresh times unchanged for one final 2026 push with Neon and Helium. | [X](https://x.com/_mohansolo/status/2137657618319728735) |
| `2026-12-24 22:51` | `@_mohansolo` | Gemini | Holiday global Gemini quota reset ending a 19-day gap—plus a reset system upgrade ensuring global resets leave your scheduled weekly refresh time unchanged. | [X](https://x.com/_mohansolo/status/2136233307503525904) |
| `2026-12-05 22:05` | `@_mohansolo` | Gemini | Global Gemini quota reset for everyone celebrating Google Antigravity reaching 5 million weekly active users. | [X](https://x.com/_mohansolo/status/2129336314948681895) |
| `2026-12-01 06:19` | `@_mohansolo` | Gemini | Global Gemini quota reset for all Antigravity users alongside retiring Gemini 3.8 Flash and Argon to consolidate capacity around Gemini 4 Neon. | [X](https://x.com/_mohansolo/status/2127648858826223888) |
| `2026-11-26 07:19` | `@_mohansolo` | Gemini | Global Gemini quota reset for all Antigravity users for Thanksgiving, alongside rapid user growth. | [X](https://x.com/_mohansolo/status/2125851902009311306) |
| `2026-11-23 20:16` | `@_mohansolo` | Gemini | Global Gemini quota reset alongside tier upgrades (Carbon for Paid Pro, Hydrogen for all users) and merging the separate Pro Argon bucket into the general Gemini pool. | [X](https://x.com/_mohansolo/status/2124960419429458207) |
| `2026-11-21 09:18` | `@_mohansolo` | Gemini | Global Gemini quota reset following caching improvements (+22% quota efficiency on Gemini 4 Neon). | [X](https://x.com/_mohansolo/status/2124070033534161407) |
