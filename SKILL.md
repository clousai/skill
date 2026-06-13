---
name: clous-sec-filings
description: Use when the user asks about SEC filings, EDGAR, 10-K/10-Q/8-K, insider trades (Form 3/4/5), 13F holdings, Form D raises, investment advisers, material events, cybersecurity disclosures, or wants to monitor company filings and business changes. Clous provides entity-resolved SEC data with agent-native APIs for searching, extracting, and analyzing regulatory filings.
---

# Clous SEC Filings

Clous is an agent-native API for SEC/EDGAR filings. Use it to search filings, extract structured financials, analyze insider trades and 13F holdings, score material events, and answer financial questions grounded in regulatory disclosures with citations.

## Setup
- Get a free key at [clous.ai](https://clous.ai) (`clous_live_...`). Set `CLOUS_API_KEY`.
- If the **Clous MCP server** is connected (49 tools), prefer its tools over raw HTTP — it handles auth.

## API basics
- Base URL `https://api.clous.ai`; auth `Authorization: Bearer $CLOUS_API_KEY`.
- **Envelope** (every endpoint): `{ data: [...], page: {limit, next_cursor, has_more}, as_of, source, query_echo, warnings }`.
- **Pagination**: cursor-based — pass `?cursor=<page.next_cursor>`, stop when `has_more` is false. Never offset.
- **Token efficiency**: `?fields=a,b.c` (dot-paths) or `?output_schema={JSON Schema}` projects each record.

## Which endpoint to use
**Find filings**: `/v1/filings` (search by cik/ticker/form/date) · `/v1/full-text` (full text of bodies, 2001+) · `/v1/entities` (resolve ticker→CIK).
**Extract from a filing**: `/v1/filings/{accession}/extract?item=1A|7|5.02` (sections) · `/v1/filings/{accession}/events` (classify 8-K items) · `/v1/filings/{accession}/insiders` (Form 3/4/5) · `/v1/filings/{accession}/subsidiaries`.
**Financials**: `/v1/financials/{cik}` (XBRL company facts) · `/v1/financial-statements`.
**Insider/ownership**: `/v1/insider` (Form 3/4/5) · `/v1/insider/form144` · `/v1/ownership` (13D/G).
**Institutional**: `/v1/holdings` + `/v1/managers` (13F).
**Other datasets**: `/v1/raises` (Form D) · `/v1/advisers` (ADV) · `/v1/funds/holdings` (N-PORT) · `/v1/board` · `/v1/compensation` · `/v1/cyber-incidents` (8-K Item 1.05) · `/v1/enforcement`.
**Monitoring**: `GET /v1/events` (normalized business-change feed) · `/v1/monitors` (CRUD) · `/v1/webhooks/endpoints`.
**AI**: `GET /v1/filings/{accession}/briefing` (materiality + direction + summary) · `POST /v1/answer` (grounded, cited Q&A; scope with cik/ticker/accession) · `POST /v1/chat/completions` (OpenAI-compatible; point OpenAI clients at `base_url=https://api.clous.ai/v1`, `model="clous"`).

## MCP tools (when connected)
49 tools; key ones: `search_filings`, `full_text_search`, `resolve_entity`, `get_company_financials`, `search_insider_transactions`, `get_insider_filing`, `search_13f_holdings`, `search_13f_managers`, `search_advisers`, `search_form_d_raises`, `extract_filing_section`, `get_8k_events`, `cyber_incidents`, `list_events`, `create_monitor`, `get_account`.

## Scoring on events & briefings
Events and briefings carry rule-based **materiality** (1 low → 3 high) and **direction** (bullish/bearish/neutral/ambiguous). These are deterministic; AI summaries in a briefing are best-effort.

## Always cite
For every claim, cite the source filing: accession + EDGAR URL + company + filed date. The envelope's `source`/evidence and the `/v1/answer` `citations[]` give you these.

## More
- Worked patterns: [recipes.md](recipes.md) (8-K triage, insider clusters, 13F QoQ, risk-factor diff, grounded Q&A).
- Parameter reference: [reference/endpoints.md](reference/endpoints.md).
- Docs: [docs.clous.ai](https://docs.clous.ai) · MCP: [github.com/clousai/Mcp](https://github.com/clousai/Mcp).
