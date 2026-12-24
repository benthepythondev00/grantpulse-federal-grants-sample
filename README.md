# GrantPulse US Federal Grant Opportunities Sample

Real 308-row snapshot of open US federal grant opportunities from the GrantPulse public API, which normalizes the official Grants.gov public grant opportunity API. The snapshot was captured on 2026-12-24. It has zero synthetic rows and no personal data.

- Public dataset mirror: https://github.com/benthepythondev00/grantpulse-federal-grants-sample
- Raw CSV mirror: https://raw.githubusercontent.com/benthepythondev00/grantpulse-federal-grants-sample/main/grantpulse-us-federal-grant-opportunities-sample.csv
- Raw JSONL mirror: https://raw.githubusercontent.com/benthepythondev00/grantpulse-federal-grants-sample/main/grantpulse-us-federal-grant-opportunities-sample.jsonl
- Raw metadata card: https://raw.githubusercontent.com/benthepythondev00/grantpulse-federal-grants-sample/main/metadata-card.json
- Raw JSON Schema: https://raw.githubusercontent.com/benthepythondev00/grantpulse-federal-grants-sample/main/schema.json
- CSV file: `grantpulse-us-federal-grant-opportunities-sample.csv` (116,609 bytes)
- JSONL file: `grantpulse-us-federal-grant-opportunities-sample.jsonl` (237,574 bytes)
- JSON Schema: `schema.json`
- Machine-readable metadata card: `metadata-card.json`
- Provenance and file hashes: `provenance.json`

## Live paid feed and API

This sample is a static preview. The live feed refreshes daily and is sold as GrantPulse subscriptions.

- Live API and docs: https://grants.listingrail.com/federal-grant-alerts-api
- Search endpoint: https://grants.listingrail.com/api/grants (keyless up to 200 rows per call)
- CSV export: https://grants.listingrail.com/api/grants/export.csv (keyless 25 rows; up to 5,000 rows with a Solo or Team API key)
- JSON export: https://grants.listingrail.com/api/grants/export.json (keyless 25 rows; up to 5,000 rows with a Solo or Team API key)
- Remote MCP server: https://grants.listingrail.com/mcp/ (five read-only tools, up to 10 rows per call keyless)
- OpenAPI document: https://grants.listingrail.com/openapi.json
- Pricing: https://grants.listingrail.com/#pricing (Solo $79/month or $790/year; Team $149/month or $1,490/year for 5 seats)
- Support: https://grants.listingrail.com/support
- Terms of use: https://grants.listingrail.com/terms
- Privacy policy: https://grants.listingrail.com/privacy

## Provenance and method

`scripts/build_datarade_sample.py` pages through `GET https://grants.listingrail.com/api/grants?limit=200&offset=...` with `X-IE-Probe: 1` and writes the CSV, JSONL and `provenance.json`. At capture time the API reported 308 open grants and all 308 were included, so the sample is the complete open docket at that moment. Rows are sorted by earliest close date, then opportunity ID.

Fields come from the live GrantPulse API response. No values are filled or estimated. `category_name` and `eligibility_tags` are GrantPulse normalized labels derived from Grants.gov funding activity categories and applicant type codes; the source JSON field `eligibility_raw` was empty for the snapshot, so rows without source applicant types carry GrantPulse's documented broad default tags. `official_url` is the official Grants.gov detail URL for each opportunity ID.

The generator intentionally excludes four live API fields from this static sample:

- `agency_historical_median`: a heuristic agency benchmark baseline, not a measured award.
- `synopsis`: can be templated when Grants.gov supplies no synopsis.
- `days_until_close` and `closing_soon`: relative to the generation date and stale in a static file.

## Schema

CSV uses the header below with lists joined by `;`, booleans as `true` or `false`, and empty cells for null values. JSONL uses one object per line with typed arrays, numbers, booleans and nulls as described in `schema.json`.

| Column | JSONL type | CSV format | Description |
|---|---|---|---|
| `opportunity_id` | string | plain | Grants.gov opportunity ID. |
| `opportunity_number` | string | plain | Grants.gov opportunity number. |
| `title` | string | plain | Opportunity title as published by Grants.gov. |
| `agency_code` | string | plain | Grants.gov agency code. |
| `agency_name` | string | plain | Administering federal agency or office name. |
| `top_agency_code` | string | plain | Top-level federal agency code derived from `agency_code`. |
| `category_name` | string | plain | GrantPulse normalized category label. |
| `eligibility_tags` | array of strings | semicolon-separated | GrantPulse normalized applicant eligibility tags. |
| `award_ceiling_usd` | number or null | decimal USD or empty | Award ceiling as published by Grants.gov. |
| `award_floor_usd` | number or null | decimal USD or empty | Award floor as published by Grants.gov. |
| `estimated_funding_usd` | number or null | decimal USD or empty | Estimated program funding as published by Grants.gov. |
| `cost_sharing` | boolean | true or false | Whether Grants.gov marks cost sharing as required. |
| `open_date` | string | YYYY-MM-DD or empty | Opportunity open or posting date. |
| `close_date` | string | YYYY-MM-DD or empty | Application close date; empty for rolling or omitted deadlines. |
| `opportunity_status` | string | plain | Grants.gov opportunity status at snapshot time (`posted`). |
| `cfda_numbers` | array of strings | semicolon-separated | CFDA / Assistance Listing numbers. |
| `official_url` | string | URL | Official Grants.gov detail page URL. |
| `source_updated_at` | string | ISO 8601 timestamp | Timestamp of the GrantPulse ingest run that last updated the record. |

## Data quality at snapshot time

- Rows: 308. Unique opportunity IDs: 308. Unique opportunity numbers: 308.
- Agencies: 36. GrantPulse categories: 8. Total listed ceiling in the live stats: $966,237,999.
- Field coverage: `official_url` 308/308 (100.0%), `close_date` 271/308 (88.0%), `award_ceiling_usd` 85/308 (27.6%), `award_floor_usd` 20/308 (6.5%), `estimated_funding_usd` 44/308 (14.3%), `eligibility_tags` 308/308 (100.0%).
- Blank award and date cells are real source gaps and are not imputed.
- Personal data: none. The file contains public agency, program and opportunity fields only.

## Official source and attribution

- Official source: Grants.gov public federal grant opportunity API (api.grants.gov).
- Attribution notice required by the Grants.gov API Terms & Conditions: "This product uses the Grants.gov API but is not endorsed or certified by the U.S. Department of Health and Human Services."
- GrantPulse is not affiliated with Grants.gov, the U.S. Department of Health and Human Services or USAspending.gov.
- Upstream terms: https://grants.gov/api/terms-conditions. Product terms: https://grants.listingrail.com/terms.

## Datarade sample upload notes

- CSV is 116,609 bytes (under the 10 MB CSV limit); JSONL is 237,574 bytes (under the 1 MB JSON limit).
- The CSV header has 18 unique names, no empty cells and no line breaks.
- Datarade previews the first 10 CSV rows. Rows are sorted by earliest close date so the preview opens with time-sensitive deadlines.
- The file name matches the product listing slug: `US Federal Grant Opportunities Data`.
