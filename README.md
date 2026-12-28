### Raffael Pimentel Ribeiro
Agentes de IA, servidores MCP e backends orientados a eventos.

#### Stack

| Área | Ferramentas |
| --- | --- |
| **Agentes e LLMs** | LangGraph, MCP, tool calling, AWS Bedrock, OpenAI, Anthropic, Ollama |
| **RAG e busca** | pgvector, OpenSearch, Bedrock Knowledge Bases, busca híbrida, reranking, Graph RAG |
| **Qualidade e custo de IA** | evals, LLM-as-judge, guardrails, Langfuse, prompt caching, LLM routing |
| **Backend** | Python, FastAPI, Flask, Node.js, TypeScript, NestJS, SSE |
| **Dados e mensageria** | PostgreSQL, Oracle, MongoDB, Redis, SQS, Databricks |
| **Cloud e infra** | AWS (Lambda, ECS, S3, Cognito), Docker, Terraform, CloudFormation, GitHub Actions |
| **Observabilidade** | OpenTelemetry, Grafana, Loki, Prometheus |

#### O que dá para construir com isso

- **Assistentes multiagente**, com triagem, especialistas e revisão da resposta antes de chegar ao usuário
- **Servidores MCP** que funcionam em qualquer harness, como Claude Code e Codex
- **RAG e Graph RAG** sobre documentos, wikis e repositórios de código
- **Controle de consumo de IA**, com limite por usuário e bloqueio em tempo real
- **IA conectada a sistemas legados e ERPs**, via APIs e bancos como Oracle
- **Pipelines assíncronos** com streaming, filas e padrões de resiliência (Circuit Breaker, Bulkhead, Saga)

#### Na prática

- [rethread-agents](https://github.com/RaFF43L/rethread-agents): assistente multiagente de um brechó online, com FastAPI, LangGraph, busca semântica em pgvector e LLM-as-judge
- [agent-task-triage](https://github.com/RaFF43L/agent-task-triage): triagem em LangGraph com loop de qualidade; troca entre Bedrock, Ollama e APIs no padrão OpenAI

---
[LinkedIn](https://www.linkedin.com/in/raffael-pimentel-backend-senior) · [rafaelribeirosousa013@gmail.com](mailto:rafaelribeirosousa013@gmail.com)
