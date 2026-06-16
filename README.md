# Mental Health Access Analysis

## What this project is
A production-grade data pipeline built on the NSDUH 2022 federal dataset
to analyze mental health service access rates across the United States.
Built to demonstrate end-to-end data platform ownership: ingestion,
staging, transformation, governance, security, and CI/CD.

## Current State — June 15 2026 (honest baseline)

### What exists today
- /data folder — unknown contents, needs audit
- /dbt folder — unknown state, needs audit  
- /src folder — unknown contents, needs audit
- NSDUH 2022 TSV zip file — raw data source is here

### What is broken or incomplete
- No ingestion script with validation or retry logic
- No medallion architecture (bronze/silver/gold)
- No data dictionary
- No data contract
- No tests
- No CI/CD
- No logging
- No Azure integration
- No documentation

### What is missing entirely
- Raw landing zone (/data/raw/)
- dbt models (staging, intermediate, marts)
- GitHub Actions workflow
- Azure Key Vault secrets management
- Architecture Decision Records
- dbt docs with lineage

## Data Source
**Dataset:** NSDUH 2022 (National Survey on Drug Use and Health)
**Format:** TSV (zipped)
**Owner:** SAMHSA
**PII:** No
**File:** NSDUH-2022-DS0001-bndl-data-tsv_v2.zip

## Target Architecture

[NSDUH TSV]

|

v

[ingest.py] -- schema validation -- hash check -- retry logic

|

v

[/data/raw/] <- untouched landing zone

|

v

[dbt bronze: stg_nsduh] <- typed, renamed

|

v

[dbt silver: int_nsduh_cleaned] <- deduped, nulls handled

|

v

[dbt gold: mart_access_by_state] <- answers business questions

|

v

[dbt docs] <- lineage, catalog, data dictionary


## Business Questions This Will Answer
1. Which states have the lowest mental health service access rates?
2. What demographic groups have the least access?
3. How does access vary by income level and geography?

## Next Steps (in order)
1. Audit existing /data, /dbt, /src folders
2. Unzip NSDUH file and inspect the schema
3. Build ingest.py with validation
4. Initialize dbt and build medallion layers
5. Write data dictionary and data contract
6. Add GitHub Actions CI
7. Wire Azure Key Vault
8. Write ADRs