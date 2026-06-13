# Clous API — endpoint parameter reference

Every endpoint returns the envelope `{ data, page{limit,next_cursor,has_more}, as_of, source, query_echo, warnings }`. Auth: `Authorization: Bearer $CLOUS_API_KEY`. Paginate with `?cursor=<next_cursor>`.

## /v1/filings
`cik`, `form_type` (e.g. 10-K, 8-K, 4), `q` (name substring), `filed_from`/`filed_to` (YYYY-MM-DD), `sic`, `state_of_incorp`, `is_xbrl`, `accession`, `limit` (≤100), `cursor`.

## /v1/full-text
`q` (keyword or "exact phrase", required), `forms` (comma list), `date_from`/`date_to`, `ciks` (comma list), `limit`.

## /v1/entities
`cik`, `ticker`, `q`, `sic`, `state_of_incorp`, `limit`.

## /v1/insider
`issuer_cik`, `issuer` (name), `owner_cik`, `owner` (name), `trans_code` (P/S/A/M/F), `acquired_disposed` (A/D), `derivative` (bool), `date_from`, `min_value_usd`, `limit`.

## /v1/holdings  ·  /v1/managers
holdings: `manager`, `issuer`, `cusip`, `min_value`, `limit`. managers: `q`, `aum_min`, `limit`.

## /v1/financials/{cik}
Path: `cik`. Query: `concept` (e.g. `us-gaap:Revenues`) to filter. Returns XBRL company facts.

## /v1/filings/{accession}/extract
`item` (e.g. `1A`, `7`, `5.02`) — required. Returns the cleaned section text.

## /v1/filings/{accession}/events  ·  /briefing  ·  /insiders  ·  /subsidiaries  ·  /crowdfunding  ·  /proxy-votes
Path: `accession`. No query params (except proxy-votes pagination). `briefing` returns `materiality` (1-3), `direction`, AI `summary`/`what_it_means`/`what_to_watch`, `basis`.

## /v1/answer  (POST)
Body: `q` (required), `cik` | `ticker` | `accession` (scope), `forms` (comma list), `max_sources` (1–8), `output_schema` (JSON Schema for structured answers). Returns `answer`, `citations[]`, `basis`.

## /v1/chat/completions  (POST, OpenAI-compatible)
Body: `{ model: "clous", messages: [...] }`. The last user message is answered, grounded in filings; citations + basis ride under `clous`.

## /v1/events  ·  /v1/monitors  ·  /v1/webhooks
events: `event_type`, `cik`, `ticker`, `importance`, `min_materiality` (1-3), `direction`, `date_from`, `cursor`. monitors: POST/GET/PATCH/DELETE (`name`, `target_type`, `target_value`, `signals[]`, `min_materiality`, `cadence`, `metadata`, `trigger_on_create`, `webhook_endpoint_id`). webhooks: `POST/GET /v1/webhooks/endpoints`, `GET /v1/webhooks/deliveries`.

## Other datasets (all GET, cursor-paginated)
`/v1/raises` (Form D), `/v1/advisers`(+`/{crd}`), `/v1/ownership` (13D/G), `/v1/funds/holdings` (N-PORT), `/v1/funds/providers` (N-CEN), `/v1/board`, `/v1/compensation`, `/v1/insider/form144`, `/v1/enforcement`, `/v1/cyber-incidents`, `/v1/sources` (catalog, no auth).

## Errors
401 (bad/missing key), 422 (validation), 429 (rate limit — check `Retry-After`), 502 (EDGAR upstream), 503 (AI not configured). Errors return `{error|detail: {code, message, ...}}`.
