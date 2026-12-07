# LarLink

Atendimento no WhatsApp para imobiliárias: entende o que o lead procura, busca no catálogo real e passa a conversa para um corretor na hora certa.

> 🔒 Código-fonte privado. Este repositório é uma apresentação do projeto.

<!-- Adicione aqui um print ou GIF com dados fictícios: ![LarLink](screenshots/painel.png) -->

## O problema
O lead chega pelo WhatsApp, escreve em várias mensagens curtas e precisa de resposta com imóveis que existem de verdade no catálogo.

## Principais funcionalidades
- Atendimento por texto, áudio e imagem via WhatsApp Cloud API
- Busca híbrida de imóveis: filtros estruturados + busca vetorial (RAG)
- Agente com function calling, que só responde depois do resultado real da busca
- Passagem para o corretor humano
- Coleta diária do catálogo a partir do site da imobiliária
- Multi-tenant: uma instância atende várias imobiliárias

## Stack
- **Backend:** Python 3.12, FastAPI, arq
- **IA:** Gemini
- **Dados:** PostgreSQL + pgvector, Redis
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Infra:** Docker Compose, Oracle Cloud

## Arquitetura
```
WhatsApp -> API (webhook) -> Redis (debounce) -> Worker <-> Gemini
                                                   |
                                          PostgreSQL + pgvector
Scraper diário -> catálogo e embeddings
```

## Decisões técnicas
- **Debounce de mensagens:** várias linhas seguidas viram um único turno.
- **Isolamento entre clientes:** o modelo nunca escolhe de qual imobiliária são os dados.
- **Regra de negócio no código:** não depende de o prompt ser obedecido.
- **Reescrita da v1:** saiu de Windmill + Supabase para uma base versionada e testável.

## Status
Em desenvolvimento.
