# 🏗️ Architecture Projects

Hands-on labs that turn reference architectures into working code and infrastructure.
Each project is first tested locally against cloud emulators (🐳 Floci on OrbStack) and only then deployed to a real cloud account with minimal or free SKUs.

| # | Project | Cloud | Status |
|---|---------|-------|--------|
| 01 | [🤖 AI-assisted request processing (trámites con IA)](01-tramites-ia-azure/) | Azure | ✅ Local e2e on Floci · ☁️ IaC ready |
| 01 | [🤖 AI-assisted request processing (trámites con IA)](01-tramites-ia-aws/) | AWS | ✅ Local e2e on Floci (Terraform + Lambda) · ☁️ IaC ready |

## 🧭 Conventions

- 🐍 **Code**: Python 3.12, hexagonal architecture (`domain` + `ports` + `api` + cloud `adapters`). Only adapters, entry points, bootstrap and infra differ per cloud; `./scripts/check_parity.sh` fails if the rest drifts.
- 🧱 **IaC**: Terraform (OpenTofu compatible) under each project's `infra/`.
- 🧪 **Tests**: `pytest` unit tests for the domain and API contract + an HTTP end-to-end script (`scripts/e2e.py`) and demo data (`scripts/seed_demo.py`), identical in both clouds.
- 💸 **Cost first**: free tiers or serverless pay-per-use, a monthly budget alert, and a documented teardown.
- 📐 **Diagrams**: source `.drawio` files live in [`docs/`](docs/).

## 🐳 Local emulators

| Container | Port | Use |
|-----------|------|-----|
| `floci-aws` | 4566 | AWS APIs (S3, SQS, SNS, DynamoDB, Lambda, API Gateway…) |
| `floci-azure` | 4577 | Azure APIs (Blob, Queue, Cosmos DB, Key Vault…) |
| `floci-ui` | 4500 | Web console for both |
