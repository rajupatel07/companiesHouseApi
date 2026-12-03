# companiesHouseApi

Ingestion pipeline that extracts company data from the **Companies House API** and lands it as raw JSON in the **Bronze layer** of Unity Catalog.

> **Scope:** This project covers Bronze ingestion only. No silver/gold transformations — the original API responses are preserved in full so nothing is lost.

---

## What Gets Ingested

For each company in the config, three endpoints are extracted:

| Dataset | Companies House Endpoint | Records Retrieved |
| --- | --- | --- |
| Company Overview | `/company/{company_number}` | 1 per company |
| Filing History | `/company/{company_number}/filing-history` | All pages (100 per page) |
| Company Officers | `/company/{company_number}/officers` | All pages (100 per page) |

## Bronze Tables

All three tables live in `adhoctask.companyhouse` and share the same schema:

| Column | Type | Purpose |
| --- | --- | --- |
| `company_number` | string | Companies House company number |
| `company_name` | string | Company name |
| `extracted_at` | timestamp | When the data was retrieved (UTC) |
| `raw_json` | string | Original API response/record in JSON format |

| Table | Contents |
| --- | --- |
| `adhoctask.companyhouse.bronze_company_overview` | 20 rows — one overview per company |
| `adhoctask.companyhouse.bronze_company_filings` | 59,848 rows — all filing records |
| `adhoctask.companyhouse.bronze_company_officers` | 1,238 rows — all officer records |

## Project Structure

```
companiesHouseApi/
├── README.md
└── src/
    ├── companies_house_ingestion.ipynb   # ingestion notebook
    └── config.json                       # catalog, schema, companies, secrets refs
```

## Configuration (`src/config.json`)

- `catalog` / `schema` — where the Bronze tables are written (`adhoctask` / `companyhouse`)
- `api_base_url` — `https://api.company-information.service.gov.uk`
- `secret_scope` / `secret_key` — Databricks secret scope and key holding the API key
- `page_size` — records per API page (100)
- `companies` — list of 20 UK-listed companies (name + company_number), e.g. Shell plc `04366849`, HSBC `00617987`, BP `00102498`

## Authentication & Security

- The API key is stored in **Databricks Secrets** (scope `companies-house-scope`) — never hardcoded
- Companies House uses **HTTP Basic Authentication**: the API key is the username with an empty password → `auth=(api_key, "")`

## Rate Limiting

Companies House allows **600 requests per 5-minute window**. Exceeding it returns `429 Too Many Requests`.

The notebook handles this by:

1. Wrapping every per-company, per-endpoint extraction in try/except and recording failures
2. Waiting out the window (`time.sleep(310)`) when 429s occur
3. Retrying **only the failed operations** (no re-download of successful data), with `time.sleep(1)` between retries

## Ingestion Flow (notebook)

1. Create catalog/schema if not present
2. Load `config.json` and read the API key from Databricks Secrets
3. Test the API connection on a single company
4. Define reusable extraction functions:
   - `get_company_overview(company_number)`
   - `get_paginated_data(endpoint, company_number)` — handles pagination via `items_per_page` + `start_index`
5. Dry run: build and save all three Bronze tables for one company (Shell plc)
6. Full ingestion: loop over all 20 companies, collecting rows in memory and tracking failures
7. On rate-limit failures: wait for the window to reset and retry only failed operations
8. Write all rows to the three Bronze tables

## Data Quality Validation

After ingestion, the notebook verifies:

- Record counts and distinct company counts per table (20 companies in all three)
- No duplicate company numbers in `bronze_company_overview`
- No NULL `raw_json` records in any table

All checks passed on the latest run (2026-12-03).