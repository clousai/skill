# Clous skill — worked recipes

## 1. 8-K triage with materiality
```
GET /v1/filings?q=Tesla&form_type=8-K&limit=5         # recent 8-Ks
GET /v1/filings/{accession}/briefing                  # materiality 1-3 + direction + summary
GET /v1/filings/{accession}/events                    # classified items (5.02, 2.02, ...)
GET /v1/filings/{accession}/extract?item=5.02         # full text of a specific item, if needed
```
Output: a triage table with materiality + what changed, citing each accession.

## 2. Insider-cluster detection
```
GET /v1/insider?issuer=Tesla&acquired_disposed=A&min_value_usd=100000&date_from=2026-05-01&limit=50
GET /v1/filings/{accession}/insiders                  # full ownership + footnotes for a flagged Form 4
```
Group acquisitions by insider/week; 3+ insiders buying together = signal. Strip 10b5-1/automatic.

## 3. 13F quarter-over-quarter
```
GET /v1/managers?q=Berkshire&limit=5
GET /v1/holdings?manager=Berkshire&limit=100&cursor=...   # current + prior quarter
```
Diff: new positions, exits (>80% cut), increases (>20%), decreases. Sort by $ change.

## 4. Risk-factor year-over-year
```
GET /v1/filings?q=Microsoft&form_type=10-K&limit=2        # two most recent 10-Ks
GET /v1/filings/{accession}/extract?item=1A               # Item 1A for each
```
Diff into New / Removed / Expanded / Unchanged; narrate the load-bearing changes.

## 5. Grounded earnings Q&A with citations
```
POST /v1/answer
{ "q": "What were Apple's gross margins in FY2024?", "ticker": "AAPL", "forms": "10-K" }
```
Returns `{ answer, citations: [{accession, form, url, ...}], basis: {confidence, reasoning} }`.

## Tips
- Get `/v1/filings/{accession}/briefing` first — materiality is cheaper than reading the full doc.
- Use `?fields=` to cut tokens when you only need a few fields.
- Cursor pagination: fetch `page.next_cursor` until `has_more` is false.
- Ongoing tracking → `/v1/monitors` + webhooks; ad-hoc → `/v1/filings` + `/v1/events`.
