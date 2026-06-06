<!--
  GITHUB WIKI — página _Sidebar (copy-paste integral no editor "Create new page" → título: _Sidebar)
  Os links [[...]] devem coincidir com o título EXACTO de cada página na Wiki.
  Se um link não resolver, renomeie a página na Wiki ou ajuste o texto entre [[ ]].
  Substituir <owner>/<repo> pelos valores reais do GitHub.
-->

**[KernelBot](Home)** · ACL — Agente de Contexto Local

> Tutor com **BM25** + LLM sobre aulas indexadas em MySQL. SSOT técnico também em [`docs/wiki/`](https://github.com/<owner>/<repo>/tree/main/docs/wiki).

---

### Começar aqui

| Perfil | Páginas |
|--------|---------|
| Aluno / curioso | [[Início, guia público]] → [[FAQ — utilizador do chat]] |
| Novo contribuidor | [[Início, guia público]] → [[Como contribuir]] → [[Staging e testes locais]] |
| Dev / RAG | [[Visão geral]] → [[Arquitetura]] → [[Gates e decisões de retrieval]] |
| Operador | [[Integração ISS (Fase 5b)]] → [[Configuração]] → [[Staging e testes locais]] |

---

### Camada pública

- [[Home]]
- [[Início, guia público]]
- [[FAQ — utilizador do chat]]
- [[Como contribuir]]

---

### Visão & arquitetura

- [[Visão geral]]
- [[Arquitetura]]
- [[Estrutura do código]]
- [[Fluxos operacionais]]

---

### RAG & retrieval

- [[BM25 e chunking]]
- [[Enriquecimento léxico (Opção B2)]]
- [[Gates e decisões de retrieval]]
- [[Referência de prompts]]

**Fluxo resumido:** query → BM25 → `reason` → chunks no prompt → LLM → advisory/override pós-geração.

---

### API & interface

- [[APIs e protocolo SSE]]
  - `POST /chat` · SSE `[ACL_META]` · `history` · `/reload`
- [[Frontend e UI]]
  - Pin · scope hints · `localStorage` · Nova conversa

---

### Dados & pipeline

- [[Dados e MySQL]]
- [[Integração ISS (Fase 5b)]]
  - Ingest → MySQL → `/reload` → índice RAM

---

### Operação & ambiente

- [[Configuração]]
  - `.env` · `ACL_LLM_PROVIDER` · `ACL_GROUNDING_POLICY` · pin/history
- [[Staging e testes locais]]
  - `./bin/staging-setup.sh` · `./bin/staging-serve.sh` · `:8001`
- [[Segurança e observabilidade]]
  - Bearer `/reload` · redacção de segredos · logs

---

### Referência & planeamento

- [[Glossário]]
- [[Backlog e débitos técnicos]]

---

### Repositório (externo)

| Recurso | Link |
|---------|------|
| Código fonte | [github.com/<owner>/<repo>](https://github.com/<owner>/<repo>) |
| Wiki SSOT (`docs/wiki/`) | [tree/main/docs/wiki](https://github.com/<owner>/<repo>/tree/main/docs/wiki) |
| Staging local | [TESTE-LOCAL.md](https://github.com/<owner>/<repo>/blob/main/TESTE-LOCAL.md) |
| Smoke pin/escopo | [PERGUNTAS-SMOKE-ESCOPO-PIN.md](https://github.com/<owner>/<repo>/blob/main/PERGUNTAS-SMOKE-ESCOPO-PIN.md) |
| Smoke histórico chat | [PERGUNTAS-SMOKE-HISTORICO-CHAT.md](https://github.com/<owner>/<repo>/blob/main/PERGUNTAS-SMOKE-HISTORICO-CHAT.md) |

---

### Índice completo (21 páginas)

1. [[Home]]
2. [[Início, guia público]]
3. [[FAQ — utilizador do chat]]
4. [[Como contribuir]]
5. [[Visão geral]]
6. [[Arquitetura]]
7. [[Estrutura do código]]
8. [[Dados e MySQL]]
9. [[BM25 e chunking]]
10. [[Enriquecimento léxico (Opção B2)]]
11. [[Gates e decisões de retrieval]]
12. [[APIs e protocolo SSE]]
13. [[Frontend e UI]]
14. [[Fluxos operacionais]]
15. [[Integração ISS (Fase 5b)]]
16. [[Configuração]]
17. [[Staging e testes locais]]
18. [[Segurança e observabilidade]]
19. [[Glossário]]
20. [[Referência de prompts]]
21. [[Backlog e débitos técnicos]]

---

<sub>Sidebar · junho/2026 · alinhada a <code>docs/wiki/</code></sub>
