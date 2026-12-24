# ImobiSmart AI — Arquitetura de Referência Serverless RAG na AWS

[![CI DevSecOps](https://github.com/caiocesarti/aws-serverless-rag-reference/actions/workflows/ci.yml/badge.svg)](https://github.com/caiocesarti/aws-serverless-rag-reference/actions/workflows/ci.yml)
[![Live Demo (Vercel)](https://img.shields.io/badge/Vercel-Live_Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://aws-serverless-rag-reference.vercel.app/)
[![Demo na AWS (YouTube)](https://img.shields.io/badge/YouTube-Demo_na_AWS-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/37uelSDcW_Q)
[![License: MIT](https://img.shields.io/badge/License-MIT-16A34A?style=flat-square)](LICENSE)

Arquitetura de referência **Serverless RAG multi-documento** aplicada a um estudo de caso fictício do setor imobiliário (corpus técnico de 3 PDFs), implementada ponta a ponta na **AWS (`us-east-1`)** e **Next.js 15** com **citações verificáveis por página (`#page=N`)**, **IAM de menor privilégio**, **Guardrail LGPD**, **DevSecOps** e **FinOps**.

> **Status do ambiente (FinOps):** a stack na AWS (`us-east-1`) foi provisionada, validada de ponta a ponta ([vídeo da execução real](https://youtu.be/37uelSDcW_Q) e [evidências sanitizadas](docs/evidence/README.md)) e **desprovisionada após o laboratório** para manter o custo contínuo em **US\$ 0,00/mês**. A interface segue online na Vercel em `DEMO_MODE=true`: [aws-serverless-rag-reference.vercel.app](https://aws-serverless-rag-reference.vercel.app/).

**Navegação:** [Visão Geral](#1-visão-geral) · [Arquitetura & Fluxos](#2-arquitetura-e-fluxos) · [Well-Architected, FinOps & ADRs](#3-well-architected-finops-e-adrs) · [Evidências na AWS](#4-evidências-da-execução-na-aws) · [Stack & Estrutura](#5-stack-e-estrutura) · [Rodar Localmente](#6-como-rodar-e-replicar) · [Escopo & Evolução](#7-escopo-do-piloto-e-evolução-para-escala)

---

## 1. Visão Geral

- **RAG multi-documento com reranking:** Amazon Bedrock Knowledge Base (*FM Parsing* com Nova Pro + *Hierarchical Chunking* `1500/300/60` + `QUERY_DECOMPOSITION`) sobre Pinecone Serverless (`1024d`, *cosine*), **Cohere Rerank 3.5** (`top 12 → 6`) e geração com **Amazon Nova Pro** (`temperature: 0.1`).
- **Citações verificáveis por página (`#page=N`):** conversão `0-based → 1-based` de `x-amz-bedrock-kb-document-page-number`, marcações inline `[1 · p.N]` e painel lateral (`CitationDrawer`) abrindo o PDF do S3 privado direto na página citada via **Pre-signed URL SigV4 (10 min)**.
- **Segurança e LGPD em camadas:** BFF Next.js (sem expor `x-api-key` no browser), anti-CSRF (`Origin` / `Sec-Fetch-Site`), zero CORS `*`, API Gateway Usage Plan (`5 req/s`, `1.000/mês`), IAM de menor privilégio (zero `Action: "*"`), deploy keyless via GitHub OIDC e Bedrock Guardrail (`Standard`, PT-BR) bloqueando PII (`CPF_BR`, `EMAIL`, `PHONE`) e aplicando *Contextual Grounding* (`≥ 0.70`).
- **Interface de consulta e simulador determinístico:** catálogo dos 3 empreendimentos do estudo de caso (*Horizonte Barra*, *Parque das Palmeiras*, *Smart Studio Metrópole*), **Simulador SAC vs. Tabela Price** (SFH/FGTS vs. SFI, 50% RGI, ITBI 3%, alerta de LTV > 70% e regra etária `80a6m`), filtros Pinecone, formatação para WhatsApp e feedback 👍/👎 no DynamoDB.
- **Standby FinOps (`DEMO_MODE=true`):** mantém a demo navegável na Vercel a **US\$ 0,00/mês** com auditoria dos 3 PDFs da base via `/api/demo-pdf` (desativada com `404` quando `DEMO_MODE=false`).

---

## 2. Arquitetura e Fluxos

![Arquitetura Serverless RAG AWS Well-Architected — ImobiSmart AI](docs/architecture/diagrams/aws-well-architected-architecture.png)

![Fluxos Operacionais, Defesa em 4 Camadas, Ingestão KB e CI/CD OIDC](docs/architecture/diagrams/rag-security-data-flow.png)

<details>
<summary>Ver diagramas em texto (Mermaid) — Arquitetura, Consulta RAG e CI/CD OIDC</summary>

```mermaid
flowchart LR
    subgraph Vercel["Edge & Frontend (Vercel · Next.js 15)"]
        UI["ImobiSmart Workspace\nReact 19 · Tailwind v4\nSimulador SAC/Price · Citation Drawer"]
        BFF["BFF Route Handlers\n/api/chat · /api/feedback · /api/health\n(/api/demo-pdf apenas em DEMO_MODE)"]
        UI <-->|"Same-Origin HTTPS"| BFF
    end

    subgraph AWS_API["Perímetro FinOps & Compute (AWS us-east-1)"]
        APIGW["API Gateway REST\nUsage Plan (5 req/s · 1k/mês)\nx-api-key · Zero CORS *"]
        Lambda["AWS Lambda (Python 3.12 · ARM64)\n~15 KB Zip · Pre-signer · Logs JSON"]
        DDB[("DynamoDB\nOn-Demand + SSE + TTL 30d")]
    end

    subgraph AWS_AI["Amazon Bedrock"]
        Guard["Guardrail PT-BR\nLGPD PII + Grounding 0.70"]
        KB["Knowledge Base\nFM Parsing + Cohere Rerank 3.5"]
        LLM["Amazon Nova Pro"]
    end

    subgraph Vector["Vector Store & Dados"]
        Pinecone[("Pinecone Serverless\nus-east-1 · 1024d · Free Tier")]
        Secrets["Secrets Manager"]
        S3[("Amazon S3 Privado\ndocuments/ + artifacts/")]
        Secrets -.-> KB
    end

    BFF -->|"HTTPS + x-api-key"| APIGW --> Lambda
    Lambda <--> DDB
    Lambda --> Guard --> KB
    KB <--> Pinecone
    KB <--> LLM
    Lambda -.->|"Pre-signed URL (10 min)"| S3
    S3 -->|"Sync"| KB
```

Os diagramas de sequência detalhados (consulta RAG e esteira OIDC) estão em [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md#diagramas-de-sequência-mermaid).

</details>

---

## 3. Well-Architected, FinOps e ADRs

### Comparativo FinOps (Custo Mensal Estimado)

| Camada | Configuração Padrão (*Quick Create*) | Arquitetura ImobiSmart AI |
| :--- | :--- | :--- |
| **Vector Database** | OpenSearch Serverless: ~US\$ 350–700/mês | **Pinecone Serverless Starter: US\$ 0,00/mês** |
| **Proteção de Borda** | AWS WAF: ~US\$ 6–15+/mês | **API GW Usage Plan + BFF Vercel: US\$ 0,00/mês** |
| **Frontend & Compute** | EC2 / App Runner 24/7: ~US\$ 15–30/mês | **Vercel Hobby + Lambda `arm64` / DynamoDB sob demanda** |
| **Total Estimado** | **~US\$ 375 – US\$ 750 / mês** | **~US\$ 2,50 – US\$ 11,50 / mês** *(ou **US\$ 0,00/mês** em `DEMO_MODE=true`)* |

### Decisões de Arquitetura ([docs/architecture/adr/](docs/architecture/adr/README.md))

| ADR | Decisão & Trade-off | Pilares Well-Architected |
| :--- | :--- | :--- |
| [ADR-001](docs/architecture/adr/ADR-001-vector-store-pinecone-serverless.md) | Pinecone Serverless + FM Parsing + Cohere Rerank 3.5 em vez de OpenSearch Serverless | FinOps, Performance, Sustentabilidade |
| [ADR-002](docs/architecture/adr/ADR-002-rate-limiting-finops-sem-waf.md) | Defesa anti-*Denial of Wallet* em 4 camadas gratuitas sem AWS WAF | Segurança, FinOps, Confiabilidade |
| [ADR-003](docs/architecture/adr/ADR-003-cors-restritivo-e-padrao-bff.md) | Padrão BFF na Vercel e CORS restritivo (zero `*`, `x-api-key` server-only) | Segurança, Excelência Operacional |
| [ADR-004](docs/architecture/adr/ADR-004-devsecops-e-iam-menor-privilegio.md) | DevSecOps *Shift-Left* e IAM de menor privilégio (zero `Action: "*"`, ARNs escopados) | Segurança, Excelência Operacional |
| [ADR-005](docs/architecture/adr/ADR-005-fonte-canonica-kb-3-pdfs.md) | Fonte canônica de 3 PDFs oficiais + sidecars `.metadata.json` estritamente escalares | Confiabilidade, Performance |
| [ADR-006](docs/architecture/adr/ADR-006-frontend-2026-nextjs-vercel-ai-sdk.md) | Next.js 15 App Router + Route Handlers nativos em vez de Streamlit (sem SDKs extras) | Performance, Segurança, FinOps |
| [ADR-007](docs/architecture/adr/ADR-007-estrategia-containers-e-ci-cd.md) | Serverless-First (Lambda Zip `~15 KB`, sem Docker) e deploy CI/CD com GitHub OIDC | Excelência Operacional, Segurança, FinOps |

---

## 4. Evidências da Execução na AWS

[![Assistir Demonstração na AWS (YouTube)](https://img.shields.io/badge/YouTube-Assistir_Demonstração_na_AWS-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/37uelSDcW_Q)

[![Demonstração na AWS — ImobiSmart AI (clique para assistir no YouTube)](docs/evidence/screenshots/01-landing-portfolio-dark.png)](https://youtu.be/37uelSDcW_Q)

| Indicador Observado na AWS (`us-east-1`) | Valor Verificado | Detalhe |
| :--- | :---: | :--- |
| **Latência End-to-End RAG** | **`~5,5s – 9,9s`** | Query Decomposition + Pinecone Top 12 + Cohere Rerank 3.5 Top 6 + Nova Pro + Guardrail + S3 Pre-sign |
| **Índice Vetorial (Pinecone Serverless)** | **`81 vetores` · `0,64 MB / 2 GB`** | `1024d` (`cosine`), AWS `us-east-1`, Starter Free Tier (`US$ 0,00/mês`) |
| **Pacote AWS Lambda (`arm64`)** | **`~15 KB Zip`** | Zero layers / zero container; `0` alertas Ruff e Bandit |
| **Testes Automatizados (Custo Zero AWS)** | **`12` Backend + `9` Frontend/BFF** | `unittest` (Python 3.12) + `node:test` (Node 22) + TypeScript `strict` (`0` erros) |

Todas as capturas da aplicação e os prints sanitizados da console AWS/Pinecone estão em **[docs/evidence/README.md](docs/evidence/README.md)**:
[Lambda](docs/evidence/screenshots/07-aws-lambda-overview.png) · [API Gateway](docs/evidence/screenshots/08-aws-api-gateway.png) · [S3 Privado](docs/evidence/screenshots/09-aws-s3-private-bucket.png) · [Bedrock KB](docs/evidence/screenshots/10-aws-bedrock-kb.png) · [Pinecone (`81` vetores)](docs/evidence/screenshots/11-pinecone-serverless-index.png) · [DynamoDB](docs/evidence/screenshots/12-aws-dynamodb-sessions.png)

---

## 5. Stack e Estrutura

| Camada | Tecnologias |
| :--- | :--- |
| **Frontend & BFF (`apps/web/`)** | Next.js `15` (App Router) · React `19` · TypeScript `5.9` (`strict`) · Tailwind CSS `4` · Zod `3.25` · `@vercel/functions` · Node.js `22` |
| **Backend (`backend/`)** | AWS Lambda `Python 3.12` (`arm64`, `512 MB`, `~15 KB Zip`) · `boto3` · `unittest` |
| **IA & Dados** | Amazon Bedrock (Nova Pro, Titan Embed v2, Cohere Rerank 3.5, Guardrail Standard) · Pinecone Serverless · S3 Privado · DynamoDB · Secrets Manager |
| **IaC & DevSecOps** | CloudFormation (`infra/template.yaml`) · GitHub Actions (Gitleaks, Ruff, Bandit, `cfn-lint`, Checkov, OIDC) |

```text
aws-serverless-rag-reference/
├── .github/workflows/   # CI DevSecOps (ci.yml) + Deploy AWS OIDC (deploy-aws.yml)
├── apps/web/            # Frontend + BFF Next.js 15 (/api/chat, /api/feedback, /api/health, /api/demo-pdf) + 9 testes
├── backend/             # AWS Lambda Python 3.12 (handlers, schemas, bedrock_rag, s3_presigner, session_store) + 12 testes
├── infra/               # CloudFormation do backend (template.yaml) + script de empacotamento/deploy (deploy.ps1)
├── knowledge-base/      # 3 PDFs oficiais + sidecars .metadata.json escalares + sync_kb.ps1
└── docs/                # ADRs (001–007), diagramas PNG, Golden Dataset (run_eval.py), evidências e DEPLOYMENT.md
```

---

## 6. Como Rodar e Replicar

### Rodar localmente em 2 minutos sem conta AWS (`DEMO_MODE=true`)

```bash
git clone https://github.com/caiocesarti/aws-serverless-rag-reference.git
cd aws-serverless-rag-reference
npm --prefix apps/web ci
```

Crie `apps/web/.env.local` com `DEMO_MODE=true` e `ALLOWED_ORIGINS=http://localhost:3000`, e suba em `http://localhost:3000`:

```bash
npm --prefix apps/web run build
npm --prefix apps/web run start
```

### Replicação na AWS, CI/CD OIDC e Guia Completo de Testes
Consulte **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)** para:
- Provisionamento completo na AWS (`S3`, `Pinecone`, `Secrets Manager`, `Bedrock KB`, `Guardrail` e stack `CloudFormation`);
- Configuração de deploy contínuo via **GitHub OIDC**;
- Suítes de testes (`12` Python + `9` Node), smoke tests de segurança (`403` CSRF / `415` Content-Type) e avaliação com o Golden Dataset ([docs/evaluation/run_eval.py](docs/evaluation/run_eval.py)).

---

## 7. Escopo do Piloto e Evolução para Escala

Itens mantidos fora do piloto por disciplina FinOps e mapeados como próximos passos para uso multi-usuário corporativo:

- **Autenticação & RBAC:** Cognito / Clerk / SSO OIDC com JWT Authorizer no API Gateway e isolamento multi-tenant.
- **Rate Limiting Distribuído:** substituir o bucket em memória das Serverless Functions da Vercel por Upstash Redis ou DynamoDB.
- **IaC dos Recursos de Base:** separar o bootstrap stateful (`S3`, `Secrets Manager`, `Bedrock KB`, `Guardrail`) em um stack CloudFormation dedicado.
- **Observabilidade & Borda:** alarmes no CloudWatch, tracing distribuído (X-Ray / OpenTelemetry), testes E2E (Playwright) e AWS WAF se o volume público justificar o custo fixo.

---

**Autor:** Caio Cesar — [caiocesar.tec.br](https://caiocesar.tec.br/) · [GitHub (@caiocesarti)](https://github.com/caiocesarti) · **Licença:** [MIT](LICENSE)
