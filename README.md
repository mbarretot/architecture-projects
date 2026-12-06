# 🏗️ Architecture Projects

![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?logo=amazonwebservices&logoColor=white)
![OpenTofu](https://img.shields.io/badge/OpenTofu-1.13-FFDA18?logo=opentofu&logoColor=black)
![Architecture](https://img.shields.io/badge/architecture-hexagonal-6E40C9)

Hands-on labs that turn reference architectures into **working code and infrastructure**.
Each use case is designed once, implemented on **Azure and AWS with the same domain logic**, tested locally against cloud emulators, and only then deployed to a real account with free or pay-per-use SKUs and a documented teardown.

Every use case lives in its own repository. This one is the index.

## 📚 Projects

| # | Project | Clouds | Status |
|---|---------|--------|--------|
| 01 | [🏦 Pension Intake AI · intelligent request intake for pension funds](https://github.com/mbarretot/pension-intake-ai) | Azure · AWS | ✅ Deployed end to end on Azure and AWS |
| 02 | [🤖 AWS Ops Copilot · multi-agent assistant for SRE and FinOps](https://github.com/mbarretot/aws-ops-copilot) | AWS | ✅ Built |

---

## 🏦 01 · Pension Intake AI

A pension fund receives citizen requests as documents. The system extracts the text, classifies and summarizes it with an LLM, screens it for harmful content, makes it searchable by meaning, and routes it to a human analyst whose decision closes the request and notifies the applicant.

| Azure | AWS |
|-------|-----|
| [![Azure logical architecture](https://raw.githubusercontent.com/mbarretot/pension-intake-ai/main/docs/P1_Arquitectura_Logica_Azure.gif)](https://github.com/mbarretot/pension-intake-ai#%EF%B8%8F-choose-your-cloud) | [![AWS logical architecture](https://raw.githubusercontent.com/mbarretot/pension-intake-ai/main/docs/P1_Arquitectura_Logica_AWS.gif)](https://github.com/mbarretot/pension-intake-ai#%EF%B8%8F-choose-your-cloud) |

- **Azure**: API Management · Functions Flex · Document Intelligence · Azure OpenAI · Content Safety · AI Search · Cosmos DB
- **AWS**: API Gateway · Lambda · Textract · Bedrock (Claude, Titan) · Guardrails · S3 Vectors · DynamoDB
- **Built twice, end to end**: pick the Azure or the AWS implementation; both share one hexagonal Python core.

➡️ [Code, architecture diagrams and deploy guide](https://github.com/mbarretot/pension-intake-ai)

## 🤖 02 · AWS Ops Copilot

Ask "why did the bill go up?" or look up a runbook, and get an answer with citations. An orchestrator delegates to specialist agents (Costs and Runbooks) that call read-only tools exposed as MCP behind an AgentCore Gateway. It has no write tool by design.

[![AWS Ops Copilot logical architecture](https://raw.githubusercontent.com/mbarretot/aws-ops-copilot/main/docs/AWS_Ops_Copilot_Arquitectura_Logica.gif)](https://github.com/mbarretot/aws-ops-copilot)

- **AWS**: Bedrock AgentCore (Runtime, Gateway) · Strands Agents · Lambda · Bedrock Knowledge Bases · S3 Vectors · KMS · IAM
- **Secure by default**: Gateway with `AWS_IAM`, SigV4-signed requests, least-privilege roles.
- **Infrastructure as code**: Terraform with its own test suite, plus five ADRs and a cost estimate.

➡️ [Code, architecture diagrams and decisions](https://github.com/mbarretot/aws-ops-copilot)

## 🧭 Conventions

- 🐍 **Code**: Python 3.12, hexagonal architecture. Only adapters, entry points, bootstrap and infra differ per cloud.
- 🧱 **IaC**: OpenTofu or Terraform, with one-command deploy and teardown per cloud.
- 🧪 **Tests**: `pytest` for the domain and API contract, plus an HTTP end-to-end script, identical in both clouds.
- 🐳 **Local first**: Floci emulators for AWS (`:4566`) and Azure (`:4577`) before any real deploy.
- 💸 **Cost first**: free tiers or serverless pay-per-use, a monthly budget alert, and a documented teardown.
- 🔐 **No secrets in git**: credentials live in the cloud (Managed Identity, Key Vault, IAM) or in local, gitignored variable files.
