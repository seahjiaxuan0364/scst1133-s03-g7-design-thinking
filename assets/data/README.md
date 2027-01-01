# Sample Multi-Faculty Datasets (`assets/data/`)

Simulated multi-faculty sample datasets for 124 students in 31 UTM Johor Bahru project groups (**12 FC**, **10 FKE** and **9 FKM**) demonstrating JomKerja's standardized `site_id` template, cleaning rules and Malaysia PDPA 2010 anonymization.

| File | Description |
|---|---|
| [`sample-contributions-raw.csv`](sample-contributions-raw.csv) | 312 raw multi-site records across 31 groups containing inconsistent faculty spellings, mixed date formats, 19 duplicate submissions and 9 records with errors (5 marks outside the limit and 4 matric problems). |
| [`sample-contributions-clean.csv`](sample-contributions-clean.csv) | 293 deduplicated records (`284` clean `VALID` rows and `9` flagged rows for review) standardized to official `site_id` codes (`FC`, `FKE` and `FKM`), ISO dates (`YYYY-MM-DD`), SHA-256 hashed `member_hash`, `CAD_LAB_UPLOAD` source mapping and explicit `quality_flag` statuses. |

> **Note:** `FC`, `FKE` and `FKM` entries in these CSV files are simulated sample data created to demonstrate cross-faculty consolidation, cleaning and PostgreSQL serving calculations in line with the SCST1133 Data Engineering project guide. External spreadsheets are ingested as input files only, never used as database storage.

The six cleaning rules and the data template are in [`docs/04-prototype.md`](../../docs/04-prototype.md#4-data-template-ingestion-plan--cleaning-rules).
