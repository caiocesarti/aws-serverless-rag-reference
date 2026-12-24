# Evidências da Execução na AWS & QA — ImobiSmart AI

Este diretório reúne a demonstração em vídeo (hospedada no YouTube para manter o repositório leve) e as capturas de tela geradas durante a validação manual ponta a ponta contra o frontend Next.js 15 conectado à stack Serverless ativa na **AWS (`us-east-1`)** (Amazon Bedrock Nova Pro + Knowledge Base + Pinecone Serverless + Cohere Rerank 3.5 + Guardrail LGPD + S3 Pre-signed URLs + DynamoDB).

> **Nota FinOps:** após a conclusão da validação e registro das evidências abaixo, os recursos provisionados na conta AWS foram desprovisionados para manter o custo contínuo em US\$ 0,00/mês. A demonstração interativa segue disponível na Vercel em `DEMO_MODE=true`.

---

## Demonstração Ponta a Ponta na AWS (YouTube)

[![Assistir Demonstração na AWS (YouTube)](https://img.shields.io/badge/YouTube-Assistir_Demonstração_na_AWS-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/37uelSDcW_Q)

| Gravação | Escopo Validado no Ambiente AWS Real (`us-east-1`) | Resultado |
| :--- | :--- | :---: |
| [Demonstração Manual E2E na AWS (YouTube)](https://youtu.be/37uelSDcW_Q) | Teste manual completo contra o backend real na AWS: navegação do portfólio (3 empreendimentos), Simulador SAC vs. Tabela Price (com card determinístico no chat), filtros Pinecone/persona, consultas RAG multi-documento com citações por documento e página (`[1 · p.N]`), abertura inline do PDF oficial via S3 Pre-signed URL (`#page=N`) e proteção Guardrail | **PASS** |

---

## Capturas de Tela da Aplicação (`.png`)

1. **Landing & Galeria Fotográfica (Dark Mode):** ![Landing Dark Mode](./screenshots/01-landing-portfolio-dark.png)
2. **Ficha Técnica do Empreendimento & Regras-Chave:** ![Ficha Parque das Palmeiras](./screenshots/02-ficha-empreendimento-badges.png)
3. **Simulador SAC vs. Price (SFH + 30% Entrada + Teto 60 anos → 246m):** ![Simulador SAC vs Price](./screenshots/03-simulador-sac-price-sfh-idade.png)
4. **Filtros Pinecone (`2 filtros ativos`) & Light Mode:** ![Filtros e Light Mode](./screenshots/04-filtros-perfil-light.png)
5. **Chat RAG com Badges Inline e Card de Fonte Oficial:** ![Chat RAG Citações](./screenshots/05-chat-rag-citacoes-pagina.png)

*(O fluxo completo do `CitationDrawer` abrindo o PDF oficial na página exata `#page=N` pós-ajuste `0-based → 1-based` está registrado na [gravação no YouTube](https://youtu.be/37uelSDcW_Q).)*

---

## Evidências da Infraestrutura Provisionada (AWS `us-east-1` & Pinecone)

*(Account ID, IDs de recursos, ARNs de segredos e hosts privados foram tarjados para publicação em repositório aberto.)*

1. **AWS Lambda (`imobismart-api-prod` · Trigger API Gateway · Zero Layers):** ![AWS Lambda Overview](./screenshots/07-aws-lambda-overview.png)
2. **Amazon API Gateway REST (`imobismart-api-prod` · Regional · Usage Plan + `x-api-key` + BFF):** ![AWS API Gateway](./screenshots/08-aws-api-gateway.png)
3. **Amazon S3 Privado (Prefixos isolados `artifacts/` e `documents/`):** ![AWS S3 Bucket](./screenshots/09-aws-s3-private-bucket.png)
4. **Amazon Bedrock Knowledge Base (`imobismart-kb-prod` · `ImobiSmartBedrockKBRole` · Hierarchical Chunking + FM Parsing + Titan Embed v2 `1024d`):** ![AWS Bedrock Knowledge Base](./screenshots/10-aws-bedrock-kb.png)
5. **Pinecone Serverless (`imobismart-kb` · `81` vetores · `0.64 MB / 2 GB` · `us-east-1` · Metadados escalares planos):** ![Pinecone Serverless Index](./screenshots/11-pinecone-serverless-index.png)
6. **Amazon DynamoDB (`imobismart-sessions-prod` · `Active` · `pk`/`sk` · `On-demand`):** ![AWS DynamoDB Sessions](./screenshots/12-aws-dynamodb-sessions.png)

---

## Resumo da Verificação de Rede, Segurança e Testes

- **HTTP / Rede:** 0 erros `4xx`/`5xx` em todas as requisições da sessão (`GET /`, `GET /api/health`, `POST /api/chat`, imagens `/_next/image` e PDF via S3 Pre-signed URL com `200 OK`).
- **Security Headers & CSP:** 0 violações de `Content-Security-Policy` (inclusive no `<iframe>` S3 em `frame-src`).
- **Testes Automatizados:** `12/12 PASS` no backend Python (`backend/tests/test_backend.py`), `9/9 PASS` no frontend/BFF (`apps/web/tests/bff-security-and-demo.test.mjs`) e TypeScript `strict` com `0` erros.
