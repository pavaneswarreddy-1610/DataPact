# DataPact
# DataPact: Automated Data Contract & Lineage Gateway

DataPact is a modern, developer-first framework built to govern schema modifications and guarantee data quality inside data engineering pipelines.

## 📂 Folder Structure
```
├── .github/
│   └── workflows/
│       └── datapact-ci.yml       # Automated Schema Checking CI Workflow
├── backend/
│   └── main.py                 # SQLite-backed FastAPI Contract Registry
├── cli/
│   └── enforcer.py             # Schema Diffing CI/CD CLI tool
├── contracts/                  # Active Schema Contracts (YAML)
│   ├── users.yaml
│   ├── orders.yaml
│   └── payments.yaml
└── tests/
    ├── valid_migration.sql     # Safe database migration scenario
    └── breaking_migration.sql   # Breaking change database migration scenario
```

## 🚀 Running the Registry API
Start the FastAPI gateway service locally:
```bash
uvicorn backend.main:app --reload --port 8000
```

## 🔍 Validating Schema Changes locally
Execute the enforcer CLI to assert that SQL changes match your target contract guidelines:
```bash
python cli/enforcer.py --contract contracts/users.yaml --migration tests/valid_migration.sql
