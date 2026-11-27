# Riemann Wiki MCP server and agent skill

[Riemann Wiki](https://riemann.wiki) is a primary-source tracker and interactive guide for the November 2026 Lean 4 proof of the Riemann Hypothesis and Generalized Riemann Hypothesis. This repository holds the connection details for its public read-only MCP server and a portable [Agent Skill](skills/riemannwiki/SKILL.md). Nothing needs to be installed locally.

- **MCP endpoint:** `https://riemann.wiki/mcp` (Streamable HTTP)
- **Auth:** none. Public read-only data and citation tools — no API key or signup required.
- **Registry name:** `wiki.riemann/riemannwiki` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=wiki.riemann/riemannwiki)
- **Site & mirrors:** [riemann.wiki](https://riemann.wiki) · [llms.txt](https://riemann.wiki/llms.txt) · [llms-full.txt](https://riemann.wiki/llms-full.txt) · [RSS](https://riemann.wiki/updates.xml)

## Connect

**Claude Code**

```bash
claude mcp add --transport http riemannwiki https://riemann.wiki/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "riemannwiki": {
      "type": "http",
      "url": "https://riemann.wiki/mcp"
    }
  }
}
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.riemannwiki]
url = "https://riemann.wiki/mcp"
```

In Claude Desktop or ChatGPT, add `https://riemann.wiki/mcp` as a custom connector.

## Tools

| Tool | What it does |
| --- | --- |
| `get_proof_status` | Return current primary-source status of the Lean 4 verification, human-readable paper progress, Clay $1M Millennium Prize status, key metrics, and primary URLs. |
| `list_verifications` | Return independent kernel checks (`status`: `pass \| running \| open`), community trackers, and unsettled items. |
| `list_reactions` | Return sourced mathematician, verifier, and institutional commentary (`stance` filter). |
| `list_updates` | Return reverse-chronological daily progress updates (`tag` and `limit` filters). |
| `list_videos` | Return the documentary video series roadmap and published episode links. |

## Open REST API & page mirrors

All data is also available over unauthenticated HTTP GET:

- `GET https://riemann.wiki/api/v1/status`
- `GET https://riemann.wiki/api/v1/verifications` (`?status=pass|running|open`)
- `GET https://riemann.wiki/api/v1/reactions` (`?stance=...`)
- `GET https://riemann.wiki/api/v1/updates` (`?tag=...&limit=20`)
- `GET https://riemann.wiki/api/v1/videos`
- `GET https://riemann.wiki/index.md`, `/guide.md`, `/verification.md` (`.md` or `.json` on any page)

## Agent Skill (`skills/riemannwiki/SKILL.md`)

```bash
npx skills add RiemannWiki/riemannwiki-mcp
```

## Support

Questions or source corrections: `support@riemann.wiki`.
