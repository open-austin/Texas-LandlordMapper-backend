# Texas LandlordMapper Backend

Express API and Cloud SQL PostgreSQL schema for Texas LandlordMapper, a partnership between Greater Austin Tenants Organizers (GATO) and Open Austin.

Related repositories: [data pipeline](https://github.com/open-austin/Texas-LandlordMapper) · [frontend](https://github.com/open-austin/Texas-LandlordMapper-frontend) · [design](https://github.com/open-austin/Texas-LandlordMapper-design).

> **Provisional extraction:** This repository was extracted locally from `backend/` on `feature/frontend-search-filter-ui` (preserving Tingting's `feature/google-cloud-backend` history and subsequent search/group updates) as part of a structural decoupling proposal. `main` remains uncommitted until the team reviews and accepts this split.

## Local Development

Install dependencies and start the API against a local PostgreSQL database:

```bash
npm install
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/landlordmapper \
ALLOWED_ORIGINS=http://landlordmapper.localhost:5173 \
npm run dev
```

Run tests:

```bash
npm test
```

## Endpoints

- `GET /health`
- `GET /v1/properties/search?q=Congress&limit=25&offset=0`
- `GET /v1/properties/group/:groupId?limit=25&offset=0`

Property search queries address, property ID (`situs_pid`), owner names (`owner_name`, `owner_name_scraped`), and legal-entity names (`corp_business_name`) across multi-token queries using exact/prefix/substring priority and PostgreSQL `pg_trgm` `word_similarity` (`<%`) for typos. `GET /v1/properties/group/:groupId` returns linked properties sharing a `group_assign` cluster ID.

## Google Cloud Deployment

Target Google Cloud resources:

- Project: `landlord-mapper-texas-triangle`
- Cloud SQL instance: `landlord-mapper-etl` (`us-central1`, PostgreSQL)
- Database: `landlordmapper`
- Source dataset: `gs://landlord-mapper-public-data/owners_data_total_supp.csv`

Apply `sql/001_create_properties.sql` (including `pg_trgm` and `group_assign` indexes) and `sql/002_finish_import.sql` after CSV import (`sql/import_columns.txt`). Cloud Run receives `INSTANCE_CONNECTION_NAME`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (Secret Manager), and `ALLOWED_ORIGINS`.

## Project Workflows

Workflow procedures live in the pinned [project-workflows](project-workflows/README.md) submodule, configured by [docs/workflow.toml](docs/workflow.toml). Cross-repo GitHub Project tracking guidance is in [docs/workflows/github-project.md](docs/workflows/github-project.md).
