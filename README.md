# Clous Agent Skill

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) that teaches Claude to use the **[Clous API](https://clous.ai)** for SEC/EDGAR filings — searching, extracting, analyzing insider trades / 13F holdings / financials, and monitoring regulatory events, always with citations.

## Install

**Claude Code** — clone into your skills directory (or add via your plugin/marketplace):
```
git clone https://github.com/clousai/skill ~/.claude/skills/clous-sec-filings
```

**Claude Desktop / API** — package `SKILL.md` (+ `recipes.md`, `reference/`) and upload via the Skills API, or point your skills config at this folder.

## Setup
1. Free key at [clous.ai](https://clous.ai) → `export CLOUS_API_KEY=clous_live_...`
2. (Optional) connect the **Clous MCP server** for direct tool access — [github.com/clousai/Mcp](https://github.com/clousai/Mcp) or hosted at `https://mcp.clous.ai/mcp`.

## What it covers
- Clous API basics (base URL, auth, envelope, cursor pagination, field projection)
- A decision guide: which endpoint for filings / financials / insider / 13F / Form D / advisers / events / monitoring / AI
- The 49 MCP tools (preferred when connected)
- Worked recipes ([recipes.md](recipes.md)) and a parameter reference ([reference/endpoints.md](reference/endpoints.md))
- Materiality (1–3) + direction scoring, and a citation discipline

## Example
> **User:** "What material events did Apple file this week?"
> Claude searches recent 8-Ks (`search_filings`), classifies items (`get_8k_events`), pulls materiality/direction (`/briefing`), and answers with each accession + EDGAR URL cited.

## Resources
[docs.clous.ai](https://docs.clous.ai) · [llms.txt](https://docs.clous.ai/llms.txt) · [github.com/clousai/Mcp](https://github.com/clousai/Mcp)

## License
MIT — see [LICENSE](LICENSE).
