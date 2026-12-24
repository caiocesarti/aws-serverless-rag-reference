# ImobiSmart AI — Arquitetura de Referência Serverless RAG na AWS

[![CI DevSecOps](https://github.com/caiocesarti/aws-serverless-rag-reference/actions/workflows/ci.yml/badge.svg)](https://github.com/caiocesarti/aws-serverless-rag-reference/actions/workflows/ci.yml)
[![Live Demo (Vercel)](https://img.shields.io/badge/Vercel-Live_Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://aws-serverless-rag-reference.vercel.app/)
[![Demo na AWS (YouTube)](https://img.shields.io/badge/YouTube-Demo_na_AWS-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/37uelSDcW_Q)
[![License: MIT](https://img.shields.io/badge/License-MIT-16A34A?style=flat-square)](LICENSE)

> **Arquitetura de referência Serverless RAG** aplicada a um **estudo de caso fictício do setor imobiliário** (corpus técnico de 3 PDFs), implementada ponta a ponta na **AWS (`us-east-1`)** e **Next.js 15** com **citações verificáveis por documento e página (`#page=N`)**, **IAM de menor privilégio**, **Guardrail LGPD**, **DevSecOps** e **FinOps**.

> **Status do ambiente (FinOps):** a stack na AWS (`us-east-1`) foi provisionada, validada de ponta a ponta ([vídeo da execução real](https://youtu.be/37uelSDcW_Q) e [capturas sanitizadas](docs/evidence/README.md)) e **desprovisionada após o encerramento do laboratório** para manter o custo contínuo em **US\$ 0,00/mês**. A interface permanece online na Vercel em `DEMO_MODE=true`: [aws-serverless-rag-reference.vercel.app](https://aws-serverless-rag-reference.vercel.app/).

**Navegação rápida:** [Visão Geral](#1-visão-geral) · [Arquitetura AWS](#2-arquitetura-aws-well-architected) · [Fluxos & CI/CD](#3-fluxos-operacionais-segurança-e-cicd) · [Well-Architected & FinOps](#4-aws-well-architected-e-finops) · [ADRs](#5-decisões-de-arquitetura-adrs) · [Evidências na AWS](#6-evidências-da-execução-na-aws-vídeo-e-screenshots) · [Stack & Estrutura](#7-stack-e-estrutura-do-monorepo) · [Como Replicar](#8-como-replicar-o-projeto) · [Testes](#9-testes-e-verificação) · [Escopo & Evolução](#10-escopo-do-piloto-e-evolução-para-escala)

---

## 1. Visão Geral

Este repositório documenta e implementa um piloto funcional de **RAG multi-documento** sobre um estudo de caso fictício (*ImobiSmart Incorporadora — Salvador/BA*), baseado em um corpus controlado de 3 PDFs técnicos (catálogo de empreendimentos, convenção de condomínio e manual de crédito). O foco técnico é demonstrar rastreabilidade de fontes, controles de segurança em camadas e disciplina de custos sem complexidade acidental:

- **Retrieval multi-documento com reranking:** Amazon Bedrock Knowledge Base (*FM Parsing* com Nova Pro + *Hierarchical Chunking* `1500/300/60` + `QUERY_DECOMPOSITION`) sobre Pinecone Serverless (`1024d`, *cosine*), **Cohere Rerank 3.5** (`top 12 → 6`) e geração com **Amazon Nova Pro** (`temperature: 0.1`).
- **Citações verificáveis por página (`#page=N`):** conversão determinística de `x-amz-bedrock-kb-document-page-number` (`0-based → 1-based`), marcações inline `[1 · p.N]`, cards com código/arquivo `.pdf` e painel lateral (`CitationDrawer`) abrindo o PDF do S3 privado direto na página citada via **Pre-signed URL SigV4 (10 min)**.
- **Proteção LGPD e controle de alucinação:** Amazon Bedrock Guardrail (`Standard`, PT-BR) bloqueando PII (`CPF_BR`, `EMAIL`, `PHONE`) e aplicando *Contextual Grounding* (`≥ 0.70`).
- **Interface de consulta e simulador determinístico:** catálogo dos 3 empreendimentos (*Residencial Horizonte Barra*, *Parque das Palmeiras Residence* e *Smart Studio Metrópole*), **Simulador SAC vs. Tabela Price** (enquadramento SFH/FGTS vs. SFI, 50% de desconto no 1º RGI pela Lei 6.015/73, estimativa de ITBI em 3%, alerta de LTV > 70% na Price e regra etária `idade + prazo ≤ 80 anos e 6 meses`), filtros por persona (`Corretor`/`Comprador`) e domínio Pinecone, formatação para WhatsApp e feedback 👍/👎 no DynamoDB.
- **Standby FinOps (`DEMO_MODE=true`):** flag opcional server-side que mantém a interface e a auditoria de PDFs (`/api/demo-pdf`, restrita aos 3 PDFs da base e desativada com `404` quando `DEMO_MODE=false`) operando na Vercel a **US\$ 0,00/mês** com a stack AWS desligada.

---

## 2. Arquitetura AWS Well-Architected

![Arquitetura Serverless RAG AWS Well-Architected — ImobiSmart AI](docs/architecture/diagrams/aws-well-architected-architecture.png)

<details>
<summary>Ver versão em texto (Mermaid) da arquitetura</summary>

```mermaid
flowchart LR
    subgraph Vercel["Edge & Frontend (Vercel · Next.js 15)"]
        UI["ImobiSmart Workspace\nReact 19 · Tailwind v4 · Dark Mode\nGaleria + Simulador SAC/Price\nCitation PDF Drawer (#page=N)"]
        BFF["BFF Route Handlers\n/api/chat · /api/feedback · /api/health\n(/api/demo-pdf apenas em DEMO_MODE)\nZod + Origin/CSRF + Rate Limit (15/min)"]
        UI <-->|"Same-Origin HTTPS"| BFF
    end

    subgraph AWS_API["Perímetro FinOps & Compute (AWS us-east-1 · Sem WAF)"]
        APIGW["Amazon API Gateway REST\nUsage Plan (5 req/s · Burst 10 · 1k/mês)\nx-api-key Obrigatória · Zero CORS *"]
        Lambda["AWS Lambda (Python 3.12 · ARM64)\nImobiSmartChatLambdaRole (~15 KB Zip)\nPage Extractor + S3 Pre-signer + Logs JSON"]
        DDB[("Amazon DynamoDB\nOn-Demand + SSE + TTL 30d\nSessões & Feedback")]
    end

    subgraph AWS_AI["Amazon Bedrock"]
        Guard["Bedrock Guardrail (Standard PT-BR)\nLGPD PII (CPF/Email/Tel)\n+ Contextual Grounding 0.70"]
        KB["Bedrock Knowledge Base\nFM Parsing (Nova Pro) + Hierarchical\nQuery Decomposition + Cohere Rerank 3.5"]
        LLM["Amazon Nova Pro\nus.amazon.nova-pro-v1:0"]
    end

    subgraph Vector["Vector Store FinOps"]
        Pinecone[("Pinecone Serverless\nAWS us-east-1 · 1024d · cosine\nStarter Free Tier ($0/mês)")]
        Secrets["AWS Secrets Manager\nimobismart/pinecone/api-key"]
        Secrets -.-> KB
    end

    subgraph DataObs["Dados Privados & Observabilidade"]
        S3[("Amazon S3 Privado\nBlock Public Access + Versioning\nSSE-S3 + DenyInsecureTransport\ndocuments/ (3 PDFs + .metadata.json)")]
        Obs["CloudWatch Logs (30d)\n+ AWS Budgets Alert ($5/mês)"]
    end

    BFF -->|"HTTPS + x-api-key"| APIGW --> Lambda
    Lambda <--> DDB
    Lambda --> Guard --> KB
    KB <--> Pinecone
    KB <--> LLM
    Lambda -.->|"Pre-signed URL (10 min · SigV4)"| S3
    S3 -->|"Sync"| KB
    Lambda --> Obs
```

</details>

---

## 3. Fluxos Operacionais, Segurança e CI/CD

![Fluxos Operacionais, Defesa em 4 Camadas, Ingestão KB e CI/CD OIDC](docs/architecture/diagrams/rag-security-data-flow.png)

### 3.1 Consulta RAG segura e abertura de PDF em `#page=N`

```mermaid
sequenceDiagram
    autonumber
    actor User as Corretor / Comprador
    participant UI as Next.js 15 UI
    participant BFF as Next.js BFF (/api/chat)
    participant APIGW as API Gateway (Usage Plan)
    participant Lambda as AWS Lambda (Python 3.12 ARM64)
    participant Bedrock as Bedrock (Guardrail + KB + Rerank + Nova Pro)
    participant S3 as Amazon S3 Privado
    participant DDB as DynamoDB (TTL 30d)

    User->>UI: Envia pergunta + filtros (persona, imóvel, domínio)
    UI->>BFF: POST /api/chat (Same-Origin HTTPS)
    Note over BFF: Camadas 1–3: Origin/CSRF (403) · Rate Limit 15/min (429) · JSON ≤ 4KB + Zod (415/413/400)
    BFF->>APIGW: POST /v1/chat + x-api-key (server-only)
    Note over APIGW: Camada 4: Usage Plan (5 req/s · Burst 10 · 1.000/mês)
    APIGW->>Lambda: AWS_PROXY Invocation
    Lambda->>Bedrock: RetrieveAndGenerate (Guardrail LGPD + Query Decomposition + Cohere Rerank 3.5)
    Bedrock-->>Lambda: Resposta Markdown + Citations + x-amz-bedrock-kb-document-page-number
    Lambda->>S3: Gera Pre-signed URL SigV4 (TTL 600s, trava anti-path-traversal em documents/*)
    Lambda--)DDB: Registra telemetria sem PII (latência, códigos citados, guardrail_action)
    Lambda-->>BFF: JSON com answer ([1]), citations (codigo_doc, titulo, arquivo, pagina, presigned_url)
    BFF-->>UI: Repassa resposta + emite métricas @vercel/functions
    UI-->>User: Exibe badges [1 · p.N] e cards de fontes oficiais
    User->>UI: Clica na citação [1 · p.N]
    UI->>S3: Carrega PDF direto no iframe via Pre-signed URL + #page=N (sem proxy)
```

### 3.2 Esteira DevSecOps e deploy sem chaves estáticas (GitHub OIDC)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Engenheiro
    participant GH as GitHub Actions (ci.yml / deploy-aws.yml)
    participant OIDC as AWS IAM OIDC Provider
    participant S3 as S3 Bucket (artifacts/)
    participant CFN as AWS CloudFormation
    participant API as GET /v1/health

    Dev->>GH: Push / Pull Request em main
    par Shift-Left Security & Quality (4 jobs paralelos)
        GH->>GH: secret-scan (Gitleaks CLI)
        GH->>GH: backend-ci (Python 3.12: compileall, ruff, bandit, 12 unittest)
        GH->>GH: frontend-ci (Node 22: npm ci, typecheck, 9 node:test, next build, npm audit)
        GH->>GH: iac-security (cfn-lint + Checkov em infra/template.yaml)
    end
    Dev->>GH: Aciona workflow_dispatch (deploy-aws.yml)
    GH->>GH: Bloqueia wildcard '*' em allowed_origins (ADR-003) + roda unittest
    GH->>OIDC: Solicita credencial temporária via JWT (id-token: write · zero chaves estáticas)
    OIDC-->>GH: Credenciais STS efêmeras (AssumeRole)
    GH->>S3: Upload do pacote Lambda Zip (~15 KB) em artifacts/
    GH->>CFN: validate-template + cloudformation deploy (CAPABILITY_NAMED_IAM)
    CFN-->>GH: Outputs da stack (ApiBaseUrl, HealthEndpoint)
    GH->>API: Smoke test GET /v1/health (HTTP 200 · custo zero Bedrock)
```

---

## 4. AWS Well-Architected e FinOps

### 4.1 Mapeamento dos 6 pilares

| Pilar Well-Architected | Implementação Concreta no Repositório | Referência |
| :--- | :--- | :--- |
| **1. Excelência Operacional** | Stack do backend em CloudFormation (`infra/template.yaml`), bootstrap dos recursos de dados/IA documentado, deploy via `deploy.ps1` ou GitHub Actions OIDC, logs JSON estruturados sem PII, métricas `@vercel/functions` e 21 testes automatizados (`12` Python + `9` Node). | [ADR-004](docs/architecture/adr/ADR-004-devsecops-e-iam-menor-privilegio.md), [ADR-007](docs/architecture/adr/ADR-007-estrategia-containers-e-ci-cd.md) |
| **2. Segurança** | Duas roles IAM segregadas de menor privilégio (zero `Action: "*"`; trust policy anti-*Confused Deputy* na role da KB), S3 privado (*Block Public Access*, `SSE-S3`, `DenyInsecureTransport`, Pre-signed URL de 10 min com bloqueio contra *path traversal*), BFF sem `x-api-key` no browser, Security Headers restritivos (`CSP`, `HSTS`, `X-Frame-Options: DENY`), zero CORS `*` e Bedrock Guardrail LGPD. | [ADR-003](docs/architecture/adr/ADR-003-cors-restritivo-e-padrao-bff.md), [ADR-004](docs/architecture/adr/ADR-004-devsecops-e-iam-menor-privilegio.md) |
| **3. Confiabilidade** | Serviços gerenciados Multi-AZ (API Gateway, Lambda, DynamoDB On-Demand, S3 Versionado, Bedrock), fallback automático para `sessionId` desconhecido no Bedrock, escrita de telemetria DynamoDB não-bloqueante e fonte canônica de 3 PDFs sem documentos conflitantes. | [ADR-005](docs/architecture/adr/ADR-005-fonte-canonica-kb-3-pdfs.md) |
| **4. Eficiência de Performance** | Lambda Python 3.12 em **ARM64 (Graviton)** com pacote de **~15 KB** (zero layers ou container), Cohere Rerank 3.5 + `QUERY_DECOMPOSITION`, cache de Pre-signed URL por arquivo na mesma resposta e Next.js 15 com imagens self-hosted e modal do simulador lazy-loaded (`next/dynamic`). | [ADR-006](docs/architecture/adr/ADR-006-frontend-2026-nextjs-vercel-ai-sdk.md), [ADR-007](docs/architecture/adr/ADR-007-estrategia-containers-e-ci-cd.md) |
| **5. Otimização de Custos (FinOps)** | Pinecone Serverless Starter (**US\$ 0/mês** vs. ~US\$ 350–700/mês do OpenSearch Serverless), controle anti-*Denial of Wallet* em 4 camadas **sem AWS WAF**, AWS Budgets Alert (US\$ 5/mês), retenção de 30d (CloudWatch/DynamoDB TTL) e `DEMO_MODE=true` na Vercel (**US\$ 0/mês** após desprovisionamento da stack AWS). | [ADR-001](docs/architecture/adr/ADR-001-vector-store-pinecone-serverless.md), [ADR-002](docs/architecture/adr/ADR-002-rate-limiting-finops-sem-waf.md) |
| **6. Sustentabilidade** | Arquitetura Serverless *scale-to-zero* (sem EC2, NAT Gateway ou ECS Fargate ociosos 24/7) executando compute em **AWS Graviton (ARM64)**. | [ADR-007](docs/architecture/adr/ADR-007-estrategia-containers-e-ci-cd.md) |

### 4.2 Comparativo FinOps (Custo Mensal Estimado em Piloto)

| Camada | Configuração Padrão (*Quick Create*) | Arquitetura ImobiSmart AI |
| :--- | :--- | :--- |
| **Vector Database** | OpenSearch Serverless: ~US\$ 350–700/mês | **Pinecone Serverless Starter: US\$ 0,00/mês** |
| **Proteção de Borda** | AWS WAF: ~US\$ 6–15+/mês | **API GW Usage Plan + BFF Vercel: US\$ 0,00/mês** |
| **Hospedagem Frontend** | Streamlit em EC2/App Runner: ~US\$ 15–30/mês | **Vercel Hobby (Next.js 15): US\$ 0,00/mês** |
| **Compute, Storage & IA** | Instâncias 24/7 + Pay-per-use | **Secrets Manager (US\$ 0,40) + Bedrock/Lambda `arm64`/DynamoDB sob demanda** |
| **Total Estimado (Ativo)** | **~US\$ 375 – US\$ 750 / mês** | **~US\$ 2,50 – US\$ 11,50 / mês** *(ou **US\$ 0,00/mês** em `DEMO_MODE=true`)* |

---

## 5. Decisões de Arquitetura (ADRs)

Os trade-offs e alternativas rejeitadas estão registrados em [docs/architecture/adr/](docs/architecture/adr/README.md):

| ADR | Decisão | Pilares Principais |
| :--- | :--- | :--- |
| [ADR-001](docs/architecture/adr/ADR-001-vector-store-pinecone-serverless.md) | Pinecone Serverless + FM Parsing + Cohere Rerank 3.5 em vez de OpenSearch Serverless | FinOps, Performance, Sustentabilidade |
| [ADR-002](docs/architecture/adr/ADR-002-rate-limiting-finops-sem-waf.md) | Rate Limiting em 4 camadas e proteção contra *Denial of Wallet* sem AWS WAF | Segurança, FinOps, Confiabilidade |
| [ADR-003](docs/architecture/adr/ADR-003-cors-restritivo-e-padrao-bff.md) | Política de CORS restritiva (zero `*`) e padrão BFF na Vercel | Segurança, Excelência Operacional |
| [ADR-004](docs/architecture/adr/ADR-004-devsecops-e-iam-menor-privilegio.md) | Práticas DevSecOps *Shift-Left* e IAM com Menor Privilégio | Segurança, Excelência Operacional |
| [ADR-005](docs/architecture/adr/ADR-005-fonte-canonica-kb-3-pdfs.md) | Fonte Canônica da Base de Conhecimento (3 PDFs oficiais + sidecars `.metadata.json` escalares) | Confiabilidade, Performance |
| [ADR-006](docs/architecture/adr/ADR-006-frontend-2026-nextjs-vercel-ai-sdk.md) | Substituição do Streamlit por Next.js 15 App Router + BFF Serverless + Tailwind CSS v4 | Performance, Segurança, FinOps |
| [ADR-007](docs/architecture/adr/ADR-007-estrategia-containers-e-ci-cd.md) | Estratégia Serverless-First (sem Docker) e CI/CD DevSecOps com GitHub OIDC | Excelência Operacional, Segurança, FinOps |

---

## 6. Evidências da Execução na AWS (Vídeo e Screenshots)

### Demonstração manual ponta a ponta na AWS (`us-east-1`)

Gravação executada contra a stack real na **AWS (`us-east-1`)** antes do desprovisionamento FinOps — validando **Next.js 15 BFF → Amazon API Gateway → AWS Lambda (Python 3.12 ARM64) → Amazon Bedrock (Nova Pro + Knowledge Base + Cohere Rerank 3.5 + Guardrail LGPD) → Pinecone Serverless → Amazon S3 Privado (Pre-signed URL `#page=N`) → Amazon DynamoDB**:

[![Assistir Demonstração na AWS (YouTube)](https://img.shields.io/badge/YouTube-Assistir_Demonstração_na_AWS-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/37uelSDcW_Q)

[![Demonstração na AWS — ImobiSmart AI (clique para assistir no YouTube)](docs/evidence/screenshots/01-landing-portfolio-dark.png)](https://youtu.be/37uelSDcW_Q)

> **Assistir no YouTube:** [https://youtu.be/37uelSDcW_Q](https://youtu.be/37uelSDcW_Q) *(navegação do portfólio, Simulador SAC vs. Price com card determinístico no chat, consultas RAG multi-documento com citações exatas por página `[1 · p.N]`, abertura do PDF privado via S3 Pre-signed URL e bloqueio de PII pelo Guardrail)*.

### Métricas observadas no ambiente AWS (`us-east-1`)

| Indicador | Valor Verificado | Observação |
| :--- | :---: | :--- |
| **Latência End-to-End RAG** | **`~5,5s – 9,9s`** | Query Decomposition + Pinecone Top 12 + Cohere Rerank 3.5 Top 6 + Nova Pro + Guardrail + S3 Pre-sign |
| **Índice Vetorial (Pinecone Serverless)** | **`81 vetores` · `0,64 MB / 2 GB`** | `1024d` (`cosine`), AWS `us-east-1`, Starter Free Tier (`US$ 0,00/mês`) |
| **Pacote AWS Lambda (`arm64`)** | **`~15 KB Zip`** | Zero layers / zero container; `0` alertas Ruff e Bandit |
| **Testes Automatizados (Custo Zero AWS)** | **`12` Backend + `9` BFF/Demo Frontend** | `unittest` (Python 3.12) + `node:test` (Node 22) + TypeScript `strict` (`0` erros) |

### Capturas de tela e infraestrutura

Todas as capturas de tela do app e os prints sanitizados da console AWS/Pinecone estão organizados em **[docs/evidence/README.md](docs/evidence/README.md)**:

| Preview | Fluxo Validado (Chrome + AWS `us-east-1`) | Status |
| :---: | :--- | :---: |
| ![Landing Dark Mode](docs/evidence/screenshots/01-landing-portfolio-dark.png) | **Portfólio & Fichas Técnicas:** 3 empreendimentos, regras construtivas, badges SFH/SFI/Airbnb | **PASS** |
| ![Simulador SAC vs Price](docs/evidence/screenshots/03-simulador-sac-price-sfh-idade.png) | **Simulador SAC vs. Price:** troca `SFI ↔ SFH`, entrada `20% → 30%`, regra etária `80a6m` (60a → 246m) e card determinístico no chat | **PASS** |
| ![Filtros e Light Mode](docs/evidence/screenshots/04-filtros-perfil-light.png) | **Filtros Pinecone, Persona & Tema:** `Corretor → Comprador`, `2 filtros ativos`, Dark ↔ Light Mode | **PASS** |
| ![Chat RAG Citações](docs/evidence/screenshots/05-chat-rag-citacoes-pagina.png) | **Chat RAG + Citações + PDF `#page=N`:** resposta Bedrock + cards de fontes + abertura inline via S3 Pre-signed URL ([ver vídeo](https://youtu.be/37uelSDcW_Q)) | **PASS** |

**Recursos provisionados durante a validação (prints sanitizados em [docs/evidence/README.md](docs/evidence/README.md)):**
[AWS Lambda](docs/evidence/screenshots/07-aws-lambda-overview.png) · [API Gateway REST](docs/evidence/screenshots/08-aws-api-gateway.png) · [S3 Privado (`artifacts/` + `documents/`)](docs/evidence/screenshots/09-aws-s3-private-bucket.png) · [Bedrock Knowledge Base](docs/evidence/screenshots/10-aws-bedrock-kb.png) · [Pinecone Serverless (`81` vetores)](docs/evidence/screenshots/11-pinecone-serverless-index.png) · [DynamoDB (`On-demand`)](docs/evidence/screenshots/12-aws-dynamodb-sessions.png)

---

## 7. Stack e Estrutura do Monorepo

| Camada | Tecnologias |
| :--- | :--- |
| **Frontend & BFF (`apps/web/`)** | Next.js `15` (App Router) · React `19` · TypeScript `5.9` (`strict`, `noUncheckedIndexedAccess`) · Tailwind CSS `4` · Zod `3.25` · `@vercel/functions` · Node.js `22` |
| **Backend Serverless (`backend/`)** | AWS Lambda `Python 3.12` (`arm64` Graviton, `512 MB`, `~15 KB Zip`) · `boto3` · `unittest` (`12` testes) |
| **IA & Vector Store** | Amazon Bedrock (`us.amazon.nova-pro-v1:0`, `amazon.titan-embed-text-v2:0`, `cohere.rerank-v3-5:0`, Guardrail Standard `us.guardrail.v1:0`) · Pinecone Serverless (`1024d`, `cosine`) |
| **Dados, IaC & DevSecOps** | Amazon S3 privado · Amazon DynamoDB (On-Demand + TTL 30d) · API Gateway REST (Usage Plan) · AWS Secrets Manager · CloudFormation · GitHub Actions (Gitleaks, Ruff, Bandit, cfn-lint, Checkov, OIDC) |

```text
aws-serverless-rag-reference/
├── .agent/                       # Regras, workflows e runbooks operacionais do projeto
├── .github/workflows/            # CI DevSecOps (ci.yml) + Deploy AWS OIDC (deploy-aws.yml)
├── apps/web/                     # Frontend + BFF (Next.js 15 + Tailwind v4)
│   ├── public/images/properties/ # Fotos arquitetônicas self-hosted (compatíveis com CSP 'self')
│   ├── src/
│   │   ├── app/api/              # BFF Route Handlers (/api/chat, /api/feedback, /api/health, /api/demo-pdf)
│   │   ├── components/           # PortfolioSidebar, PropertyBriefCard, SacPriceSimulatorModal, MessageBubble, CitationDrawer
│   │   └── lib/                  # security.ts (Origin/CSRF/RateLimit), demo-rag.ts (Standby FinOps), portfolio.ts, whatsapp-formatter.ts
│   └── tests/                    # 9 testes unitários BFF/segurança/demo (node:test)
├── backend/                      # Serverless Python 3.12 (ARM64 Graviton)
│   ├── src/handlers/             # Lambda HTTP Router (/v1/health, /v1/chat, /v1/feedback)
│   ├── src/services/             # bedrock_rag.py (page extraction + dedupe), s3_presigner.py, session_store.py
│   ├── src/schemas/              # Validação estrita de contratos em stdlib (prompt ≤ 1.000 chars)
│   └── tests/                    # 12 testes unitários (unittest, sem chamadas externas)
├── infra/                        # Infrastructure as Code (template.yaml + deploy.ps1)
├── knowledge-base/               # 3 PDFs oficiais (IMOBI-EMP-001, COND-002, FIN-003) + .metadata.json + sync_kb.ps1
└── docs/
    ├── architecture/
    │   ├── adr/                  # 7 ADRs (ADR-001 a ADR-007)
    │   └── diagrams/             # Diagramas PNG (Well-Architected + Fluxos)
    ├── evaluation/               # Golden Dataset (13 casos) + run_eval.py (stdlib Python)
    └── evidence/                 # Evidências QA (vídeo no YouTube, screenshots e prints AWS sanitizados)
```

---

## 8. Como Replicar o Projeto

### Pré-requisitos

| Ferramenta | Versão Mínima | Necessário para |
| :--- | :---: | :--- |
| **Git** | `2.40+` | Clonar o repositório |
| **Node.js & npm** | `22.x` / `10.x` | Rodar/buildar Frontend & BFF (`apps/web/`) |
| **Python** | `3.12+` | Rodar testes unitários do backend (`backend/tests/`) |
| **AWS CLI v2** + Conta AWS / Pinecone | `2.x` | Apenas para **Opção B** (deploy real na nuvem) |

---

### Opção A — Rodar Localmente em 2 Minutos sem Conta AWS (`DEMO_MODE=true`)

Ideal para avaliação técnica rápida de UX, contratos BFF e controles de segurança com **custo US\$ 0,00**:

```bash
# 1. Clonar o repositório
git clone https://github.com/caiocesarti/aws-serverless-rag-reference.git
cd aws-serverless-rag-reference

# 2. Instalar dependências do frontend/BFF
npm --prefix apps/web ci

# 3. Criar apps/web/.env.local em modo demonstrativo (sem credenciais AWS)
```

Crie o arquivo `apps/web/.env.local` com:

```env
DEMO_MODE=true
ALLOWED_ORIGINS=http://localhost:3000
RATE_LIMIT_MAX_REQUESTS=15
RATE_LIMIT_WINDOW_SECONDS=60
```

Inicie a aplicação e acesse **`http://localhost:3000`**:

```bash
npm --prefix apps/web run build
npm --prefix apps/web run start
```

> **O que pode ser testado sem AWS:** galeria fotográfica, fichas técnicas dos 3 empreendimentos, **Simulador SAC vs. Price**, filtros Pinecone, Dark/Light Mode, chat com citações (código + página + abertura do PDF via `/api/demo-pdf`), simulação de bloqueio **LGPD** (envie um CPF fictício como `123.456.789-00`), feedback 👍/👎 e proteções anti-CSRF (`403`) / Rate Limit (`429`).

---

### Opção B — Replicação Completa na AWS + Vercel

#### Passo 1 — Bucket S3 Privado e Sincronização dos 3 PDFs Canônicos
1. Crie um bucket S3 privado em `us-east-1` (`Block All Public Access = ON`, `Versioning = Enabled`, criptografia `SSE-S3` e bucket policy `DenyInsecureTransport`).
2. Autentique no AWS CLI (SSO recomendado) e sincronize os 3 PDFs + sidecars `.metadata.json` escalares:
```powershell
aws sso login --profile imobismart
$env:AWS_PROFILE = "imobismart"
.\knowledge-base\scripts\sync_kb.ps1 -BucketName "<SEU_BUCKET_S3>"
```
> **Atenção (`ADR-005`):** todos os atributos em `.metadata.json` devem permanecer **escalares planos** (`string`/`number`/`boolean` — nunca arrays JSON).

#### Passo 2 — Pinecone Serverless + AWS Secrets Manager
1. Crie um índice denso clássico (**`1024` dimensões**, métrica **`cosine`**, AWS **`us-east-1`**, Starter Free Tier) no Pinecone Serverless.
2. Armazene a API key do Pinecone no **AWS Secrets Manager** (formato `{"apiKey": "<SUA_CHAVE_PINECONE>"}`).

#### Passo 3 — Amazon Bedrock Knowledge Base e Guardrail (`us-east-1`)
1. Crie a IAM Role `ImobiSmartBedrockKBRole` seguindo o menor privilégio e a trust policy anti-*Confused Deputy* descritos na [ADR-004](docs/architecture/adr/ADR-004-devsecops-e-iam-menor-privilegio.md).
2. Crie a **Bedrock Knowledge Base** conectada ao prefixo `documents/` do S3 e ao índice Pinecone, configurando:
   - **Parsing:** Foundation Model Parsing (`Amazon Nova Pro`)
   - **Chunking:** Hierarchical (`parent: 1500`, `child: 300`, `overlap: 60`)
   - **Embeddings:** `Amazon Titan Text Embeddings v2` (`1024d`)
3. Execute o primeiro *Sync* (Ingestion Job) e confirme `0 failed documents`.
4. Crie o **Amazon Bedrock Guardrail** no tier **Standard** (suporte a PT-BR) com filtros de PII (`CPF_BR`, `EMAIL`, `PHONE`) e *Contextual Grounding* (`0.70`).
5. *(FinOps)* Configure um alerta no **AWS Budgets** (ex.: US\$ 5,00/mês).

#### Passo 4 — Deploy da Stack Serverless (CloudFormation)
Execute o script [infra/deploy.ps1](infra/deploy.ps1), que roda os **12 testes unitários**, empacota `backend/src`, envia o `.zip` para `artifacts/`, valida `infra/template.yaml` e faz o deploy da stack:

```powershell
.\infra\deploy.ps1 `
  -Profile "imobismart" `
  -Region "us-east-1" `
  -StackName "imobismart-ai-prod" `
  -EnvironmentName "prod" `
  -DocsBucketName "<SEU_BUCKET_S3>" `
  -KnowledgeBaseId "<SEU_KB_ID>" `
  -GuardrailId "<SEU_GUARDRAIL_ID>" `
  -GuardrailVersion "DRAFT" `
  -AllowedOrigins "http://localhost:3000"
```

Recupere o valor da `x-api-key` gerada pelo Usage Plan usando o `ApiKeyId` exibido nos outputs da stack (nunca commite este valor):
```powershell
aws apigateway get-api-key --api-key "<API_KEY_ID>" --include-value --region us-east-1 --profile imobismart --query "value" --output text
```

#### Passo 5 — Conectar Frontend Local ou Publicar na Vercel
- **Local (`apps/web/.env.local`):** copie [.env.example](.env.example), preencha `AWS_API_BASE_URL`, `AWS_API_KEY`, `ALLOWED_ORIGINS=http://localhost:3000` e `DEMO_MODE=false`, depois rode `npm --prefix apps/web run build` e `npm --prefix apps/web run start`.
- **Deploy na Vercel:**
  1. Importe o repositório na **Vercel** com **Root Directory** = `apps/web`.
  2. Configure as variáveis **server-side** (nunca use `NEXT_PUBLIC_`): `AWS_API_BASE_URL`, `AWS_API_KEY`, `ALLOWED_ORIGINS=https://<seu-dominio>.vercel.app`, `RATE_LIMIT_MAX_REQUESTS=15`, `RATE_LIMIT_WINDOW_SECONDS=60`.
  3. Atualize o parâmetro `AllowedOrigins` na stack AWS executando `.\infra\deploy.ps1 ... -AllowedOrigins "https://<seu-dominio>.vercel.app"`.
- **Standby FinOps pós-demo (US\$ 0/mês):** ao destruir a stack na AWS, remova `AWS_API_BASE_URL` e `AWS_API_KEY` na Vercel, defina `DEMO_MODE=true` e faça redeploy.

#### Passo 6 *(Opcional)* — Deploy Contínuo via GitHub OIDC
Para executar [.github/workflows/deploy-aws.yml](.github/workflows/deploy-aws.yml) sem chaves estáticas:
1. Configure um OIDC Identity Provider (`token.actions.githubusercontent.com`) na AWS e crie uma IAM Role restrita ao repositório/branch `main`.
2. No GitHub (*Settings → Environments → `prod`*): adicione o secret `AWS_DEPLOY_ROLE_ARN` e as variáveis `DOCS_BUCKET_NAME`, `KNOWLEDGE_BASE_ID` e `GUARDRAIL_ID`.

---

## 9. Testes e Verificação

### 9.1 Testes unitários do backend (12/12 PASS · custo zero AWS)
Cobre validação de schemas, bloqueio contra *path traversal* no S3 Pre-signer, filtros Pinecone, CORS restritivo, preservação de palavras acentuadas em citações, conversão `0-based → 1-based` de página (`pagina`/`arquivo`), tabelas Markdown GFM com citações dentro das células e cache de Pre-signed URL:

```powershell
# Criar virtualenv (primeira vez) e instalar boto3 para mocks locais
python -m venv venv
.\venv\Scripts\pip.exe install boto3

# Compilação + suíte unitária completa
.\venv\Scripts\python.exe -m compileall -q backend/src backend/tests
.\venv\Scripts\python.exe -m unittest discover -s backend/tests -v
```

### 9.2 Type-check, testes BFF/Demo, build e auditoria (frontend)
```powershell
npm --prefix apps/web run typecheck
npm --prefix apps/web test
npm --prefix apps/web run build
npm --prefix apps/web audit --audit-level=critical
```

### 9.3 Validação de IaC (CloudFormation)
```powershell
aws cloudformation validate-template --template-body file://infra/template.yaml --region us-east-1 --profile imobismart
```

### 9.4 Smoke tests de API e controles de segurança (Localhost ou Vercel)
Com o servidor rodando em `http://localhost:3000`:

```powershell
# 1) Healthcheck (HTTP 200 — "ok" na AWS ou "demo" em DEMO_MODE=true; custo zero Bedrock)
Invoke-RestMethod -Uri "http://localhost:3000/api/health" -Method Get

# 2) Proteção Anti-CSRF / Origin inválida (esperado: HTTP 403)
try {
  Invoke-RestMethod -Uri "http://localhost:3000/api/chat" -Method Post `
    -Headers @{ "Origin" = "https://evil.example"; "Content-Type" = "application/json" } `
    -Body '{"prompt":"Teste bloqueio CSRF","persona":"corretor"}'
} catch { Write-Host "Bloqueio CSRF confirmado:" $_.Exception.Response.StatusCode.value__ }

# 3) Proteção Content-Type inválido (esperado: HTTP 415)
try {
  Invoke-RestMethod -Uri "http://localhost:3000/api/chat" -Method Post `
    -Headers @{ "Origin" = "http://localhost:3000"; "Content-Type" = "text/plain" } `
    -Body "texto puro"
} catch { Write-Host "Bloqueio Content-Type confirmado:" $_.Exception.Response.StatusCode.value__ }

# 4) Consulta multi-documento com citação de documento + página (esperado: HTTP 200)
$chat = Invoke-RestMethod -Uri "http://localhost:3000/api/chat" -Method Post `
  -Headers @{ "Origin" = "http://localhost:3000"; "Content-Type" = "application/json" } `
  -Body '{"prompt":"Posso usar FGTS no Parque das Palmeiras e fazer Airbnb no Smart Studio?","persona":"corretor"}'
$chat.citations | Select-Object index, codigo_doc, pagina, titulo, arquivo | Format-Table -AutoSize
```

### 9.5 Avaliação automatizada de qualidade RAG (Golden Dataset — 13 casos)
> **Aviso FinOps:** executa 13 consultas reais ao Amazon Bedrock (com intervalo de 6s entre chamadas para evitar *throttling*). Usa apenas biblioteca padrão do Python (`urllib.request`) e deve ser executado somente com a stack AWS ativa:

```powershell
$env:AWS_API_BASE_URL = "https://<SEU_API_ID>.execute-api.us-east-1.amazonaws.com/prod"
$env:AWS_API_KEY_ID   = "<SEU_API_KEY_ID>"
.\venv\Scripts\python.exe docs/evaluation/run_eval.py
```

---

## 10. Escopo do Piloto e Evolução para Escala

Para manter o projeto coerente com o teto de custo (FinOps) de um piloto / arquitetura de referência, alguns requisitos de operação em maior escala foram mantidos fora do escopo inicial e mapeados como próximos passos:

- **Autenticação e RBAC:** adicionar login corporativo (Amazon Cognito, Clerk ou SSO OIDC) com controle de perfis e isolamento multi-tenant.
- **Rate Limiting Distribuído:** substituir o bucket em memória das Serverless Functions da Vercel por armazenamento distribuído (Upstash Redis ou Amazon DynamoDB) para consistência sob alta concorrência.
- **IaC dos Recursos de Base:** opcionalmente versionar S3, Secrets Manager, Bedrock Knowledge Base e Guardrail em CloudFormation/Terraform dedicado ao bootstrap (separado do ciclo de deploy da aplicação).
- **Observabilidade e Borda:** ativar tracing distribuído (OpenTelemetry / AWS X-Ray), alarmes no CloudWatch e avaliar AWS WAF caso o volume de tráfego público justifique o custo fixo mensal.
- **Multi-ambiente e Testes E2E:** promover pipelines separados (`dev` / `staging` / `prod`) com suíte E2E automatizada (Playwright) em ambiente efêmero.

---

## 11. Autor e Licença

- **Autor:** Caio Cesar — [caiocesar.tec.br](https://caiocesar.tec.br/) · [GitHub (@caiocesarti)](https://github.com/caiocesarti)
- **Licença:** MIT — consulte [LICENSE](LICENSE).
