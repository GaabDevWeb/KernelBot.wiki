# Índice da documentação

Mapa completo das **21 páginas** desta wiki. Use a **sidebar** à direita para navegação rápida por secções expansíveis.

**Última revisão:** junho/2026.

---

## Público

| # | Página | Conteúdo |
|---|--------|----------|
| 1 | [Home](Home) | Entrada do projecto, comandos rápidos, links principais |
| 2 | [Início — guia público](Início,-guia-público) | O que é o KernelBot, ecossistema, estado do projecto |
| 3 | [FAQ — utilizador do chat](FAQ-—-utilizador-do-chat) | Comandos, pin, memória, fontes, limites para alunos |
| 4 | [Como contribuir](Como-contribuir) | Ambiente local, testes, PR, onde mexer no código |

---

## Visão & arquitetura

| # | Página | Conteúdo |
|---|--------|----------|
| 5 | [Visão geral](Visão-geral) | Princípios, limitações, ecossistema ISS + KernelBot |
| 6 | [Arquitetura](Arquitetura) | Stack, componentes, diagramas, trade-offs |
| 7 | [Estrutura do código](Estrutura-do-código) | Pastas, módulos, responsabilidades |
| 8 | [Fluxos operacionais](Fluxos-operacionais) | Boot, chat, pin, reload, pipeline ISS |

---

## Dados & retrieval

| # | Página | Conteúdo |
|---|--------|----------|
| 9 | [Dados e MySQL](Dados-e-MySQL) | Tabela `knowledge`, contrato 1 row = 1 aula |
| 10 | [BM25 e chunking](#-BM25-e-chunking) | Silos, janelas, Opção B2, IDF em RAM |
| 11 | [Enriquecimento léxico (Opção B2)](Enriquecimento-léxico-(Opção-B2)) | Histórico de engenharia léxica ISS → BM25 |
| 12 | [Gates e decisões de retrieval](Gates-e-decisões-de-retrieval) | `DecisionReason`, advisory, grounding |

---

## API & UI

| # | Página | Conteúdo |
|---|--------|----------|
| 13 | [APIs e protocolo SSE](APIs-e-protocolo-SSE) | `POST /chat`, `history`, `ACL_META`, `/reload` |
| 14 | [Frontend e UI](Frontend-e-UI) | SSE client, pin, histórico, badges, componentes |

---

## Operação

| # | Página | Conteúdo |
|---|--------|----------|
| 15 | [Configuração](Configuração) | `.env`, variáveis ACL, prompts, providers |
| 16 | [Staging e testes locais](Staging-e-testes-locais) | Docker, scripts `bin/`, bateria de chat |
| 17 | [Segurança e observabilidade](Segurança-e-observabilidade) | Logs, redacção de segredos, fallbacks |
| 18 | [Integração ISS (Fase 5b)](Integração-ISS-(Fase-5b)) | Pipeline ingest, CI, secrets, `/reload` |

---

## Referência

| # | Página | Conteúdo |
|---|--------|----------|
| 19 | [Glossário](Glossário) | Termos do domínio (pin, advisory, anchored, …) |
| 20 | [Referência de prompts](Referência-de-prompts) | Arquitectura ACL, CL4R1T4S, guia de edição |
| 21 | [Backlog e débitos técnicos](Backlog-e-débitos-técnicos) | Concluído, pendente, decisões registadas |

---

## Leitura sugerida por perfil

| Perfil | Ordem |
|--------|-------|
| **Aluno / curioso** | [FAQ](FAQ-—-utilizador-do-chat) → [Início público](Início,-guia-público) |
| **Novo contribuidor** | [Início público](Início,-guia-público) → [Como contribuir](Como-contribuir) → [Visão geral](Visão-geral) → [Arquitetura](Arquitetura) |
| **Novo dev (técnico)** | [Visão geral](Visão-geral) → [Arquitetura](Arquitetura) → [Fluxos](Fluxos-operacionais) → [APIs](APIs-e-protocolo-SSE) |
| **Operador / deploy** | [Integração ISS](Integração-ISS-(Fase-5b)) → [Staging](Staging-e-testes-locais) → [Configuração](Configuração) |
| **RAG / retrieval** | [BM25](#-BM25-e-chunking) → [Gates](Gates-e-decisões-de-retrieval) → [Prompts](Referência-de-prompts) |

---

## Fora da wiki (repositório)

| Recurso | Link |
|---------|------|
| Código-fonte | [github.com/GaabDevWeb/KernelBot](https://github.com/GaabDevWeb/KernelBot) |
| Wiki SSOT (`docs/wiki/`) | [tree/main/docs/wiki](https://github.com/GaabDevWeb/KernelBot/tree/main/docs/wiki) |
| Staging local | [TESTE-LOCAL.md](https://github.com/GaabDevWeb/KernelBot/blob/main/TESTE-LOCAL.md) |
| Smoke pin / escopo | [PERGUNTAS-SMOKE-ESCOPO-PIN.md](https://github.com/GaabDevWeb/KernelBot/blob/main/PERGUNTAS-SMOKE-ESCOPO-PIN.md) |
| Smoke histórico chat | [PERGUNTAS-SMOKE-HISTORICO-CHAT.md](https://github.com/GaabDevWeb/KernelBot/blob/main/PERGUNTAS-SMOKE-HISTORICO-CHAT.md) |
