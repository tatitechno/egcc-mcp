# eGCC — GCC Energy Sector Price Hub (Remote MCP Server)

> **Hosted Remote MCP Endpoint:** `https://egcc.sci-database.com/api/mcp`  
> **Discovery Manifest:** `https://egcc.sci-database.com/.well-known/mcp.json`  
> **Web Explorer & Coverage:** `https://egcc.sci-database.com/coverage`  
> **Free API Key Signup:** `https://egcc.sci-database.com/keys`

**eGCC** is a provenance-first energy, utility tariff, solar PPA, desalination, petrochemical, fertilizer, metals, carbon, and macroeconomic price hub covering all six GCC states (**Qatar, Saudi Arabia, UAE, Kuwait, Oman, and Bahrain**) plus global benchmark anchors.

This repository contains **public documentation and MCP registry metadata only** for connecting AI clients to the hosted remote server.

---

## Key Capabilities

- **495 cataloged series & 36,000+ archived observations** (updated automatically via scheduled ingestion).
- **Zero silent interpolation:** Every observation carries `price_type` (`regulated_tariff`, `market_benchmark`, `official_selling_price`, `trade_unit_value`, `proxy`, `derived_estimate`), `period`, `age_days`, staleness status, and licence metadata.
- **13 Read-Only MCP Tools** (`readOnlyHint: true`):
  - `discover_series` — Filter by GCC country, commodity group, price type, or domain synonyms (`hydrogen`, `haber`, `swro`, `cbam`, `dri`, `clinker`, `gdp`).
  - `get_latest_price` — Latest verified observation + full provenance + BibTeX/RIS citation.
  - `get_batch_latest_prices` — Fetch up to 25 series in a single call with optional FX conversion.
  - `get_price_history` — Historical series with `as_of` vintage replay, CPI `real_base_year` deflation, and unit/currency conversion.
  - `evaluate_process_economics` — 11 industrial/chemical reaction pathways (Green/Grey H₂, Haber–Bosch Ammonia, Urea, Methanol, Ethane→HDPE, Aluminium, DRI–EAF Steel, SWRO Desalination, Clinker Cement) + custom BOM + optional EU ETS CBAM carbon cost.
  - `compare_gcc_country_basket` — Household (`% of 2025 GDP per capita`), industrial C&I energy bundle, and export competitiveness across all 6 GCC countries.
  - `compare_private_vs_sovereign` — Regulated domestic electricity/water/gas tariffs vs. LNG export parity & CBAM shadow prices.
  - `convert_energy_price` — Exact `GJ ↔ MMBtu ↔ MWh ↔ kWh` scaling, GCC fixed FX pegs, and explicitly flagged `derived_estimate` cross-dimension conversions.
  - `build_aligned_panel` — Align 2–6 series onto common periods with Pearson correlation *r* and spread statistics.
  - `get_coverage_matrix`, `find_nearest_alternatives`, `get_freshness_status`, `get_tariff_and_price_digest`.

---

## Quick Start (Claude Desktop / Claude Code / Cursor)

1. Get a free trial API key at **https://egcc.sci-database.com/keys**
2. Add the remote server to your MCP client configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "gcc-energy-price-hub": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://egcc.sci-database.com/api/mcp",
        "--header",
        "X-API-Key:gccp_live_YOUR_API_KEY"
      ]
    }
  }
}
```

### REST & OpenAPI 3.1 Access
- **OpenAPI 3.1 Specification:** `https://egcc.sci-database.com/api/v1/openapi.json`
- **Agent Context (`llms.txt`):** `https://egcc.sci-database.com/llms.txt`
- **Documentation:** `https://egcc.sci-database.com/docs`
