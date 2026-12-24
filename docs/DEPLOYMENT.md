# Guia de Replicação, Deploy e Testes — ImobiSmart AI

Este guia reúne o passo a passo completo para rodar o projeto localmente em modo demonstrativo, provisionar toda a arquitetura na **AWS (`us-east-1`) + Vercel**, configurar o deploy contínuo via **GitHub OIDC** e executar todos os testes e validações.

---

## Pré-requisitos

| Ferramenta | Versão Mínima | Necessário para |
| :--- | :---: | :--- |
| **Git** | `2.40+` | Clonar o repositório |
| **Node.js & npm** | `22.x` / `10.x` | Rodar e buildar Frontend/BFF (`apps/web/`) |
| **Python** | `3.12+` | Rodar testes unitários do backend (`backend/tests/`) |
| **AWS CLI v2** + Conta AWS / Pinecone | `2.x` | Apenas para **Opção B** (deploy real na nuvem) |

---

## Opção A — Execução Local sem Conta AWS (`DEMO_MODE=true`)

Ideal para avaliar interface, contratos do BFF, auditoria dos 3 PDFs (`/api/demo-pdf`) e controles de segurança a **US\$ 0,00**:

```bash
git clone https://github.com/caiocesarti/aws-serverless-rag-reference.git
cd aws-serverless-rag-reference
npm --prefix apps/web ci
```

Crie `apps/web/.env.local` com:

```env
DEMO_MODE=true
ALLOWED_ORIGINS=http://localhost:3000
RATE_LIMIT_MAX_REQUESTS=15
RATE_LIMIT_WINDOW_SECONDS=60
```

Compile e inicie em **`http://localhost:3000`**:

```bash
npm --prefix apps/web run build
npm --prefix apps/web run start
```

> **Cenários disponíveis sem AWS:** catálogo fotográfico, fichas técnicas, **Simulador SAC vs. Price**, filtros Pinecone, Dark/Light Mode, chat com citações por página + abertura dos 3 PDFs via `/api/demo-pdf`, simulação de bloqueio **LGPD** (envie um CPF fictício como `123.456.789-00`), feedback 👍/👎 e bloqueios anti-CSRF (`403`) / Rate Limit (`429`).

---

## Opção B — Replicação Completa na AWS + Vercel

### Passo 1 — Bucket S3 Privado e Sincronização dos 3 PDFs Canônicos
1. Crie um bucket S3 privado em `us-east-1` (`Block All Public Access = ON`, `Versioning = Enabled`, criptografia `SSE-S3` e bucket policy `DenyInsecureTransport`).
2. Autentique no AWS CLI (SSO recomendado) e sincronize os 3 PDFs + sidecars `.metadata.json` escalares:

```powershell
aws sso login --profile imobismart
$env:AWS_PROFILE = "imobismart"
.\knowledge-base\scripts\sync_kb.ps1 -BucketName "<SEU_BUCKET_S3>"
```

> **Atenção (`ADR-005`):** todos os atributos em `.metadata.json` devem permanecer **escalares planos** (`string`/`number`/`boolean` — nunca arrays JSON).

### Passo 2 — Pinecone Serverless + AWS Secrets Manager
1. Crie um índice denso clássico (**`1024` dimensões**, métrica **`cosine`**, AWS **`us-east-1`**, Starter Free Tier) no Pinecone Serverless.
2. Armazene a API key do Pinecone no **AWS Secrets Manager** no formato `{"apiKey": "<SUA_CHAVE_PINECONE>"}`.

### Passo 3 — Amazon Bedrock Knowledge Base e Guardrail (`us-east-1`)
1. Crie a IAM Role `ImobiSmartBedrockKBRole` seguindo o menor privilégio e a trust policy anti-*Confused Deputy* descritos em [ADR-004](architecture/adr/ADR-004-devsecops-e-iam-menor-privilegio.md).
2. Crie a **Bedrock Knowledge Base** apontando para o prefixo `documents/` do S3 e para o índice Pinecone:
   - **Parsing:** Foundation Model Parsing (`Amazon Nova Pro`)
   - **Chunking:** Hierarchical (`parent: 1500`, `child: 300`, `overlap: 60`)
   - **Embeddings:** `Amazon Titan Text Embeddings v2` (`1024d`)
3. Execute o primeiro *Sync* (Ingestion Job) e confirme `0 failed documents`.
4. Crie o **Amazon Bedrock Guardrail** no tier **Standard** (suporte a PT-BR) com filtros de PII (`CPF_BR`, `EMAIL`, `PHONE`) e *Contextual Grounding* (`0.70`).
5. *(FinOps)* Configure um alerta no **AWS Budgets** (ex.: US\$ 5,00/mês).

### Passo 4 — Deploy da Stack Serverless (CloudFormation)
Execute [infra/deploy.ps1](../infra/deploy.ps1), que executa os **12 testes unitários**, empacota `backend/src`, envia o `.zip` para `artifacts/`, valida [infra/template.yaml](../infra/template.yaml) e faz o deploy da stack:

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

Recupere o valor da `x-api-key` gerada pelo Usage Plan usando o `ApiKeyId` dos outputs da stack (nunca commite este valor):

```powershell
aws apigateway get-api-key --api-key "<API_KEY_ID>" --include-value --region us-east-1 --profile imobismart --query "value" --output text
```

### Passo 5 — Conectar Frontend Local ou Publicar na Vercel
- **Local (`apps/web/.env.local`):** copie [.env.example](../.env.example), preencha `AWS_API_BASE_URL`, `AWS_API_KEY`, `ALLOWED_ORIGINS=http://localhost:3000` e `DEMO_MODE=false`, depois rode `npm --prefix apps/web run build` e `npm --prefix apps/web run start`.
- **Deploy na Vercel:**
  1. Importe o repositório na **Vercel** com **Root Directory** = `apps/web`.
  2. Configure as variáveis **server-side** (nunca use `NEXT_PUBLIC_`): `AWS_API_BASE_URL`, `AWS_API_KEY`, `ALLOWED_ORIGINS=https://<seu-dominio>.vercel.app`, `RATE_LIMIT_MAX_REQUESTS=15`, `RATE_LIMIT_WINDOW_SECONDS=60`.
  3. Atualize o parâmetro `AllowedOrigins` na stack AWS executando `.\infra\deploy.ps1 ... -AllowedOrigins "https://<seu-dominio>.vercel.app"`.
- **Standby FinOps pós-demo (US\$ 0/mês):** ao destruir a stack na AWS, remova `AWS_API_BASE_URL` e `AWS_API_KEY` na Vercel, defina `DEMO_MODE=true` e faça redeploy.

### Passo 6 *(Opcional)* — Deploy Contínuo via GitHub OIDC
Para executar [.github/workflows/deploy-aws.yml](../.github/workflows/deploy-aws.yml) sem chaves AWS estáticas:
1. Configure o OIDC Identity Provider (`token.actions.githubusercontent.com`) na AWS e crie uma IAM Role restrita ao repositório/branch `main`.
2. No GitHub (*Settings → Environments → `prod`*): adicione o secret `AWS_DEPLOY_ROLE_ARN` e as variáveis `DOCS_BUCKET_NAME`, `KNOWLEDGE_BASE_ID` e `GUARDRAIL_ID`.

---

## Guia de Testes e Verificação

### 1. Testes unitários do backend (12/12 PASS · custo zero AWS)
```powershell
python -m venv venv
.\venv\Scripts\pip.exe install boto3

.\venv\Scripts\python.exe -m compileall -q backend/src backend/tests docs/evaluation/run_eval.py
.\venv\Scripts\python.exe -m unittest discover -s backend/tests -v
```

### 2. Type-check, testes BFF/Demo, build e auditoria (frontend)
```powershell
npm --prefix apps/web run typecheck
npm --prefix apps/web test
npm --prefix apps/web run build
npm --prefix apps/web audit --audit-level=critical
```

### 3. Validação do template CloudFormation
```powershell
aws cloudformation validate-template --template-body file://infra/template.yaml --region us-east-1 --profile imobismart
```

### 4. Smoke tests de API e controles de segurança (Localhost ou Vercel)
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

### 5. Avaliação automatizada de qualidade RAG (Golden Dataset — 13 casos)
> **Aviso FinOps:** executa 13 consultas reais ao Amazon Bedrock (com intervalo de 6s entre chamadas para evitar *throttling*). Usa apenas biblioteca padrão do Python (`urllib.request`) e deve ser executado somente com a stack AWS ativa:

```powershell
$env:AWS_API_BASE_URL = "https://<SEU_API_ID>.execute-api.us-east-1.amazonaws.com/prod"
$env:AWS_API_KEY_ID   = "<SEU_API_KEY_ID>"
.\venv\Scripts\python.exe docs/evaluation/run_eval.py
```

---

## Diagramas de Sequência (Mermaid)

### Consulta RAG segura e abertura do PDF na página citada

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

    User->>UI: Envia pergunta e filtros (persona, imovel, dominio)
    UI->>BFF: POST /api/chat (Same-Origin HTTPS)
    Note over BFF: Camadas 1-3: Origin/CSRF (403), Rate Limit 15/min (429), JSON 4KB + Zod
    BFF->>APIGW: POST /v1/chat + x-api-key (server-only)
    Note over APIGW: Camada 4: Usage Plan (5 req/s, Burst 10, 1.000/mes)
    APIGW->>Lambda: AWS_PROXY Invocation
    Lambda->>Bedrock: RetrieveAndGenerate (Guardrail LGPD + Query Decomposition + Cohere Rerank 3.5)
    Bedrock-->>Lambda: Resposta Markdown + Citations + page-number (0-based)
    Lambda->>S3: Gera Pre-signed URL SigV4 (TTL 600s, trava anti-traversal em documents/)
    Lambda-->>DDB: Registra telemetria sem PII (latencia, codigos citados, guardrail)
    Lambda-->>BFF: JSON com answer, citations (codigo_doc, pagina, presigned_url)
    BFF-->>UI: Repassa resposta e emite metricas @vercel/functions
    User->>UI: Clica na citacao [1 · p.N]
    UI->>S3: Carrega PDF direto no iframe via Pre-signed URL na pagina citada
```

### Esteira DevSecOps e deploy sem chaves estáticas (GitHub OIDC)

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
    GH->>GH: Bloqueia wildcard em allowed_origins (ADR-003) e roda unittest
    GH->>OIDC: Solicita credencial temporaria via JWT (id-token: write)
    OIDC-->>GH: Credenciais STS efemeras (AssumeRole)
    GH->>S3: Upload do pacote Lambda Zip (~15 KB) em artifacts/
    GH->>CFN: validate-template + cloudformation deploy (CAPABILITY_NAMED_IAM)
    CFN-->>GH: Outputs da stack (ApiBaseUrl, HealthEndpoint)
    GH->>API: Smoke test GET /v1/health (HTTP 200, custo zero Bedrock)
```
