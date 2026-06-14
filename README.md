<div align="center">

# Clous Agent Skill

**Teach Claude to use public-data intelligence — with citations, by default.**

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) that gives Claude a decision guide and worked recipes for the **[Clous API](https://clous.ai)**: searching SEC/EDGAR filings, extracting sections, analyzing insider trades / 13F holdings / financials, and monitoring regulatory events.

[![Docs](https://img.shields.io/badge/docs-clous.ai-blue)](https://docs.clous.ai)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-6e56cf)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills)
[![Built for AI agents](https://img.shields.io/badge/built%20for-AI%20agents-6e56cf)](https://clous.ai)
[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)

[clous.ai](https://clous.ai) · [docs.clous.ai](https://docs.clous.ai)

</div>

---

## 30-second quickstart

**Claude Code** — clone into your skills directory:

```bash
git clone https://github.com/ClousAI/skill ~/.claude/skills/clous-sec-filings
```

**Claude Desktop / API** — package `SKILL.md` (+ `recipes.md`, `reference/`) and upload via the Skills API, or point your skills config at this folder.

Then set a free key (get one at [clous.ai](https://clous.ai), 100 credits, no card):

```bash
export CLOUS_API_KEY=clous_live_...
```

Ask Claude: *"What material events did Apple file this week?"* — and it searches recent 8-Ks (`search_filings`), classifies items (`get_8k_events`), pulls materiality/direction (`/briefing`), and answers with each accession + EDGAR URL cited. **SEC/EDGAR is live today; Clous is expanding across public data.**

## Key features

- **Decision guide** — which endpoint for filings / financials / insider / 13F / Form D / advisers / events / monitoring / AI.
- **49 MCP tools** referenced (preferred when the [Clous MCP server](https://github.com/ClousAI/Mcp) is connected).
- **Worked recipes** ([recipes.md](recipes.md)) and a parameter reference ([reference/endpoints.md](reference/endpoints.md)).
- **API fundamentals** — base URL, auth, response envelope, cursor pagination, field projection.
- **Scoring + citation discipline** — materiality (1–3) and direction, with sources on every answer.

## Optional: connect the MCP server

For direct tool access, connect the **Clous MCP server** — [`Mcp`](https://github.com/ClousAI/Mcp) or hosted at `https://mcp.clous.ai/mcp`.

## Part of the Clous platform

Clous is **public data intelligence for AI agents** — entity-resolved signals from public records and the web, monitored in real time, delivered with citations. SEC/EDGAR is live today; expanding across public data.

| | |
| --- | --- |
| **Website** | [clous.ai](https://clous.ai) |
| **Docs** | [docs.clous.ai](https://docs.clous.ai) · [`llms.txt`](https://docs.clous.ai/llms.txt) |
| **Agent Skill** | [`skill`](https://github.com/ClousAI/skill) ← you are here |
| **MCP server** | [`Mcp`](https://github.com/ClousAI/Mcp) · hosted at [mcp.clous.ai](https://mcp.clous.ai) |
| **Claude Code plugin** | [`claude-code-plugin`](https://github.com/ClousAI/claude-code-plugin) |
| **SDKs** | [`clous-python`](https://github.com/ClousAI/clous-python) · [`clous-js`](https://github.com/ClousAI/clous-js) |
| **Recipes** | [`cookbook`](https://github.com/ClousAI/cookbook) |
| **Framework tools** | [`integrations`](https://github.com/ClousAI/integrations) (LangChain · LlamaIndex · OpenAI · Vercel AI · CrewAI) |

## License

MIT — see [LICENSE](LICENSE).
