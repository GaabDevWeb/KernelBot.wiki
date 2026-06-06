**[KernelBot](Home)** · ACL

<sub>RAG BM25 · MySQL · LLM anchored</sub>

---

<details open>
<summary><strong>Início</strong></summary>

- [**Índice — 21 páginas**](Índice)
- [Home](Home)
- [Início — guia público](Início,-guia-público)
- [Visão geral](Visão-geral)
- [Glossário](Glossário)

</details>

<details open>
<summary><strong>Utilizador</strong></summary>

- [FAQ — utilizador do chat](FAQ-—-utilizador-do-chat)
- [Comandos no chat](FAQ-—-utilizador-do-chat#comandos-no-início-da-mensagem)
- [Pin / Continuando…](FAQ-—-utilizador-do-chat#o-que-é-«tema-fixado»-ou-«continuando»)
- [Memória da conversa](FAQ-—-utilizador-do-chat#memória-da-conversa)
- [Fontes e badges](FAQ-—-utilizador-do-chat#o-que-significa-fonte-db)

</details>

<details>
<summary><strong>Arquitetura</strong></summary>

- [Arquitetura](Arquitetura)
- [Estrutura do código](Estrutura-do-código)
- [Fluxos operacionais](Fluxos-operacionais)
- [Boot do servidor](Fluxos-operacionais#1-boot-do-servidor)
- [Fluxo de chat](Fluxos-operacionais#2-fluxo-de-chat-happy-path)
- [Pin de contexto](Fluxos-operacionais#4-pin-de-contexto)
- [Reload de índice](Fluxos-operacionais#5-reload-de-índice)
- [Pipeline ISS](Fluxos-operacionais#6-pipeline-iss--kernelbot-produção)

</details>

<details>
<summary><strong>Dados &amp; retrieval</strong></summary>

- [Dados e MySQL](Dados-e-MySQL)
- [BM25 e chunking](#-BM25-e-chunking)
- [Enriquecimento léxico (B2)](Enriquecimento-léxico-(Opção-B2))
- [Gates e decisões](Gates-e-decisões-de-retrieval)
- [DecisionReason](Gates-e-decisões-de-retrieval#decisionreason--catálogo)
- [Pós-geração / advisory](Gates-e-decisões-de-retrieval#pós-geração-post_generation_flags)
- [Grounding strict / anchored](Gates-e-decisões-de-retrieval#contratos-de-grounding-condicionais)

</details>

<details>
<summary><strong>API &amp; UI</strong></summary>

- [APIs e protocolo SSE](APIs-e-protocolo-SSE)
- [POST /chat](APIs-e-protocolo-SSE#post-chat)
- [Campo history (POC)](APIs-e-protocolo-SSE#campo-history-poc-memória-de-conversa)
- [Protocolo SSE / ACL_META](APIs-e-protocolo-SSE#protocolo-sse)
- [/reload administrativo](APIs-e-protocolo-SSE#reload-comando-administrativo)
- [Frontend e UI](Frontend-e-UI)
- [Contrato ACL_META v=3](Frontend-e-UI#contrato-ui--acl_meta-v3)
- [Histórico no browser](Frontend-e-UI#histórico-de-conversa-browser)
- [Sessão e pin](Frontend-e-UI#sessão-e-pin-servidor)

</details>

<details>
<summary><strong>Operação</strong></summary>

- [Configuração](Configuração)
- [Provider LLM](Configuração#provider-llm-boot)
- [MySQL](Configuração#mysql-boot)
- [Pin e histórico](Configuração#contexto-fixado-pin-e-histórico)
- [Reload / health CI](Configuração#reload--health-ci)
- [Staging e testes locais](Staging-e-testes-locais)
- [Segurança e observabilidade](Segurança-e-observabilidade)
- [Integração ISS (Fase 5b)](Integração-ISS-(Fase-5b))

</details>

<details>
<summary><strong>Referência</strong></summary>

- [Referência de prompts](Referência-de-prompts)
- [Backlog e débitos técnicos](Backlog-e-débitos-técnicos)

</details>

<details>
<summary><strong>Contribuir</strong></summary>

- [Como contribuir](Como-contribuir)
- [Ambiente local](Como-contribuir#ambiente-local-kernelbot)
- [Smoke manual](Como-contribuir#smoke-manual-browser)
- [Onde mexer no código](Como-contribuir#onde-mexer-mapa-rápido)

</details>

<details>
<summary><strong>Por perfil</strong></summary>

- **Aluno** → [FAQ](FAQ-—-utilizador-do-chat)
- **Novo dev** → [Visão geral](Visão-geral) · [Arquitetura](Arquitetura) · [APIs](APIs-e-protocolo-SSE)
- **RAG / debug** → [Gates](Gates-e-decisões-de-retrieval) · [BM25](#-BM25-e-chunking) · [Prompts](Referência-de-prompts)
- **Operador** → [Staging](Staging-e-testes-locais) · [Config](Configuração) · [ISS](Integração-ISS-(Fase-5b))

</details>

---

<sub>

[Repositório](https://github.com/GaabDevWeb/KernelBot) ·
[docs/wiki/](https://github.com/GaabDevWeb/KernelBot/tree/main/docs/wiki) ·
[TESTE-LOCAL](https://github.com/GaabDevWeb/KernelBot/blob/main/TESTE-LOCAL.md)

</sub>
