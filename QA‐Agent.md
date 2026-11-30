# QA Agent

> **Requisitos entram. Playwright sai. O modelo tria a falha — não é o oráculo do teste.**

O **QA Agent** é uma ferramenta de linha de comando que roda **na sua máquina**. Ela lê documentos de requisitos (User Stories e Critérios de Aceite em Markdown), **mapeia a UI com Playwright por cada login da F5**, cruza isso com os requisitos em `ROTEIRO.json`, gera ou atualiza specs **Playwright**, executa testes E2E e, quando algo falha, usa um **LLM** para **classificar** a causa — sem substituir o Playwright como fonte da verdade sobre pass/fail.

**Versão atual:** 1.10.0 · **Em revisão:** TUI em 4 telas ([PR #1](https://github.com/ErickGomesSilva/qa-agent/pull/1)) · **Licença:** MIT · **Repositório:** https://github.com/ErickGomesSilva/qa-agent

---

## Sumário

1. [Para quem é](#para-quem-é)
2. [Princípios importantes](#princípios-importantes)
3. [O que a ferramenta faz](#o-que-a-ferramenta-faz)
4. [Fluxo de uma rodada](#fluxo-de-uma-rodada)
5. [Mapa por perfil e roteiro](#mapa-por-perfil-e-roteiro)
6. [Checkpoints, sub-agentes e retomada](#checkpoints-sub-agentes-e-retomada)
7. [Custo](#custo)
8. [Requisitos](#requisitos)
9. [Instalação](#instalação)
10. [Atualizar](#atualizar)
11. [Primeira rodada](#primeira-rodada)
12. [Origem dos requisitos (F3)](#origem-dos-requisitos-f3)
13. [Interface TUI (F1–F10)](#interface-tui-f1f10)
14. [Vários projetos](#vários-projetos)
15. [Limpar o que o agente gerou](#limpar-o-que-o-agente-gerou)
16. [Triagem de falhas](#triagem-de-falhas)
17. [F9 Resultados](#f9-resultados)
18. [F10 Agente](#f10-agente)
19. [Tags nos specs](#tags-nos-specs)
20. [Massa, jornada e k6](#massa-jornada-e-k6)
21. [Comandos CLI](#comandos-cli)
22. [Pastas e artefatos](#pastas-e-artefatos)
23. [Segurança](#segurança)
24. [Cobrança da API](#cobrança-da-api)
25. [Perguntas frequentes](#perguntas-frequentes)

---

## Para quem é

- **QAs e analistas** que têm requisitos em Markdown e querem specs executáveis sem reescrever tudo na mão.
- **Times** que precisam testar URL **interna** (VPN, localhost) — o agente roda localmente, não na nuvem.
- **Quem já usa Cursor / OpenAI / Claude / OpenRouter / Groq** e quer triagem inteligente na primeira falha.

Não é substituto de revisão humana de requisitos nem de teste exploratório formal — é **automação assistida** com rastreio honesto do que foi executado, pulado ou não coberto.

---

## Princípios importantes

| Princípio | Significado |
|-----------|-------------|
| **Playwright é o oráculo** | Passou ou falhou é decidido pelo runner, não pelo LLM. |
| **LLM tria, não “inventa verde”** | O modelo classifica *por que* falhou e pode sugerir correção de *teste* (locator), não mudar o produto. |
| **Mapa antes de gerar** | Generate lê o **roteiro** (requisitos ∩ mapa por perfil ∩ F5). Um crawl com um único login **não** dirige a geração. |
| **Heading não é consulta** | Título de página visível não prova que uma consulta/filtro funcionou. |
| **Honestidade de cobertura** | Specs `@rascunho`, `@massa` e `@sem-ui` existem para marcar o que **não** está pronto para assertar. |
| **Segredos locais** | Chaves de API e logins ficam em `.env` e `data/` — nunca no Git. |
| **Primeira falha para** | `--max-failures=1`: uma falha por vez, triagem focada, retomada controlada. |

---

## O que a ferramenta faz

1. **Lê** pasta de requisitos (US / CA em Markdown).
2. **Mapeia** a UI com Playwright **por cada login da F5** (menu, controles, HTTP 401/403) → `MAPA-PERFIL.json`.
3. **Cruza** requisitos ∩ mapa ∩ labels F5 → `ROTEIRO.json`.
4. **Gera** specs Playwright a partir do roteiro (`loginAs` no perfil da linha; consulta ≠ heading).
5. **Explora** RNs restantes (agente + **jornada** headed opcional). A jornada **não** substitui o mapa.
6. **Opcional:** **massa** (`dados.json`), **k6** após Playwright.
7. **Executa** Playwright com filtro por tag (`@executavel` por padrão).
8. **Na falha:** agente classifica → TESTE / PRODUTO / MASSA / AMBIENTE / INCONCLUSIVO.
9. **Retoma** quando for falha de teste corrigível; **segue** após PRODUTO se configurado; **quarentena** casos que esgotam retomadas.
10. **Relatórios:** `COBERTURA-RESUMO-*.md` + **`PROBLEMAS.md`**. Em interrupção fatal → **`FALHA-FATAL.md`** (onde parou).

---

## Fluxo de uma rodada

```mermaid
flowchart TD
  A[F8 Missão] --> B[Sync requisitos]
  B --> C[Mapa Playwright por login F5]
  C --> D[Join → ROTEIRO.json]
  D --> E[Sub-agente por US gera specs]
  E --> F[Auditoria]
  F --> G[Jornada / massa opcional]
  G --> H[Playwright max-failures=1]
  H -->|Passou tudo| I[k6 opcional]
  H -->|Falhou| R0[Pré-triagem por regra]
  R0 -->|Rede / credencial| P
  R0 -->|Sem regra| J[Agente tria]
  J --> K{Classe?}
  K -->|TESTE| L[Reexecuta só o caso]
  L -->|Passou| H
  L -->|Falhou| L2[Sub-agente corretor de trecho]
  L2 -->|Corrigiu| H
  L2 -->|Limite| M
  M[Quarentena ★]
  K -->|PRODUTO| N[Grava achado + webhook?]
  N --> O{Seguir suíte?}
  O -->|Sim| H
  O -->|Não| P[Pausa]
  K -->|MASSA / AMBIENTE / INCONCLUSIVO| P
  I --> Q[Relatórios F9 + PROBLEMAS.md]
  M --> Q
  P --> Q
```

---

## Mapa por perfil e roteiro

Na missão completa a ordem é **mapa → join → generate** (não o contrário).

| Artefato | Onde | Conteúdo |
|----------|------|----------|
| `MAPA-PERFIL.json` | `scripts/falhas/` | Um crawl por conta da F5: menu, controles visíveis/ausentes, HTTP **401/403** same-origin (não só 5xx) |
| `ROTEIRO.json` | `scripts/falhas/` | Linhas `us`, `ca`, `perfil`, `onde`, `fazer`, `esperado`, `specHint` |
| `PROBLEMAS.md` | `scripts/falhas/` | Bloqueios (massa/perfil), falhas Playwright, produto, HTTP 4xx do mapa, CAs sem spec, stubs |
| `FALHA-FATAL.md` | `scripts/falhas/` | Resumo automático se a rodada **interrompe** (agente Cursor caiu, limite de loops, etc.): onde parou, marcos concluídos, próximos passos (+ `.json`) |
| `CONTINUAR.md` | `scripts/falhas/` | Guia de **pausa do usuário** (P/Esc): onde parou e como o próximo Enter deve retomar |
| `RETOMAR.md` | `scripts/falhas/` | Guia de **como retomar** após **qualquer** desfecho (fatal, triagem, ok…): o que reaproveitar + próximos passos (+ `.json`) |

**Generate** usa `loginAs` no perfil da linha do roteiro. Não inventa tela que o mapa não tem.

### Pausa e CONTINUAR.md

Durante a rodada (**NO AR**):

- **P** ou **Esc** → pede **pausa** no próximo checkpoint.
- Grava `scripts/falhas/CONTINUAR.md` (+ `.json`) com onde parou, o que já concluiu e como retomar.
- Playwright em andamento é encerrado; se estiver no **agente Cursor**, a pausa vale **depois** do passo atual (pode demorar).

**Retomar:** na F8, **Enter** (sem **R** regenerate). O agente lê o CONTINUAR e costuma **pular** lógica/jornada; mapa/specs reaproveitam o fingerprint/arquivos existentes.

- F9 → **1 Relatórios** → `[continuar]`, `[falha-fatal]` ou `[retomar]`.
- Com a rodada parada, **Esc** pergunta "Sair do QA Agent?" (Enter, S ou Y sai; outra tecla cancela). **Ctrl+C** encerra o processo na hora.
- Para recomeçar limpo: apague `CONTINUAR.md` e `CONTINUAR.json`.

### Como retomar (RETOMAR.md)

No **fim de qualquer rodada** (erro fatal, pausa, triagem TESTE/PRODUTO/MASSA/AMBIENTE/INCONCLUSIVO, suíte ok, k6…):

1. A telemetria da **F8** imprime o bloco **━━ Como retomar ━━** (o que já existe no disco + o que fazer).
2. Grava `scripts/falhas/RETOMAR.md` (aberto também pela F9).
3. Regra geral: **F8 → Enter sem R** para reaproveitar mapa/roteiro/specs; **R** só se quiser forçar regeneração completa.

O quadro da missão (F8 parado) também mostra o resumo do último desfecho.

### Reuso (fingerprint)

`MAPA-PERFIL` e `ROTEIRO` guardam um **fingerprint** dos inputs (URL, F5, escopo, crawl; o roteiro inclui hashes dos CAs).

- Fingerprints iguais → **reutiliza** mapa e roteiro (sem novo crawl).
- Só requisitos/CAs mudaram → **reutiliza o mapa** e **refaz o roteiro**.
- URL / F5 / escopo mudaram (ou arquivo antigo sem fingerprint) → **refaz mapa + roteiro**.
- Tecla **R** (regenerate) na F8 → **força** mapa + roteiro + reescrita de specs.

Mudança **só na UI** do app, sem alterar URL/F5/requisitos, **não** invalida o cache — use **R**.


### Escopo geral vs focado

O mesmo motor serve run **geral** e **focado**. Recorte em `data/projects/<slug>/scripts/escopo.json` (exemplo no repo: `escopo.example.json`) ou env:

```json
{ "modo": "focado", "labels": ["operador"], "paths": ["/app/documentos"] }
```

- `QA_ESCOPO_MODO=geral|focado`
- `QA_ESCOPO_LABELS=operador,visitante`
- `QA_ESCOPO_PATHS=/app/docs,/app/fila`

Se a F5 tiver **um** acesso e as US citarem **vários** papéis, a rodada grava aviso de cobertura de permissão incompleta — não trata variante de perfil como coberta.

---

## Checkpoints, sub-agentes e retomada

*Desde a v1.10.0.*

Cada rodada grava `scripts/falhas/ESTADO.json` com as **fases** (checkpoints) e as **unidades de trabalho** (um sub-agente por US, uma correção por caso). A F8 mostra isso ao vivo:

| Ícone | Significado |
|-------|-------------|
| ✓ | fase concluída |
| ⠙ | rodando |
| ⏸ | pausada (por você, por orçamento ou aguardando aprovação) |
| ✖ | falhou |
| – | pulada nesta etapa |
| ○ | pendente |

Fases: requisitos → mapa → geração → lógica (RN) → jornada → auditoria → massa → Playwright → relatórios. Cada uma mostra tempo e custo.

### Geração por US (sub-agentes)

Com `ROTEIRO.json`, cada US vira um sub-agente **`gerador-us`** com contexto limpo: recebe só as linhas do roteiro e os CAs daquela US, e lê o mapa com `read_json`. Rodam **`QA_SUBAGENTES_PARALELOS`** por vez (padrão 2, máximo 8). Cada um grava:

- `scripts/tests/US_X.spec.ts`
- `scripts/falhas/cobertura-parts/US_X.json`

O orquestrador junta as partes em `cobertura.json`. Uma US que falha não derruba as outras.

### Retomar sem pagar de novo

Uma unidade concluída com a mesma entrada (hash do roteiro + CAs) **não roda outra vez**. Se a geração cair no meio (rede, orçamento, pausa), o próximo **Enter** gera **só as US que faltaram**, sem precisar de **Refazer**. Num projeto que já tem specs, US do roteiro sem spec também são geradas.

### Corretor de trecho

Quando a triagem diz **TESTE**:

1. O orquestrador reexecuta **só aquele caso** (`--grep`).
2. Se passar, a suíte segue.
3. Se ainda falhar, um sub-agente **`corretor-trecho`** recebe apenas o `test()` que falhou, o erro, o texto do CA e o retrato da tela (`error-context.md`) e corrige com `edit_file`. Ele não enfraquece assert; se parecer bug da aplicação, devolve "possível PRODUTO".
4. Depois de `TESTE_RESUME_LIMIT` tentativas, o caso vai para a **quarentena ★**.

### Delegar

Os agentes de geração (sem roteiro), de regras de negócio e de aprofundamento têm a ferramenta **`delegar`**: passam uma parte grande do trabalho a um especialista (`gerador-us`, `corretor-trecho`, `leitor`) e recebem só um resumo, sem encher o próprio contexto. Só um nível de delegação, no máximo **`QA_MAX_DELEGACOES`** por sessão (padrão 4).

### Aprovação

Com **`QA_APROVAR=roteiro,specs`** a rodada pausa:

- `roteiro` — antes de gerar specs, para revisar `ROTEIRO.json`;
- `specs` — antes do Playwright, para revisar os specs gerados.

O próximo **Enter** na F8 (com o mesmo conteúdo) conta como aprovado. Se o arquivo mudar, pede de novo.

Na F8 (tela Missão), com a rodada parada, **Tab** até *Aprovar roteiro* ou *Aprovar specs* e **Espaço** liga ou desliga cada pausa. Grava `QA_APROVAR` no `.env`, sem apagar outros nomes que já estejam lá.

---

## Custo

*Desde a v1.10.0.*

Cada chamada ao LLM é contada por fase e por sub-agente:

- **Cabeçalho** da TUI: total da rodada (e orçamento, se houver).
- **F8**: bloco *CUSTO (estimado)* com barra de orçamento.
- **F10**: tokens de entrada, cache e saída.
- **Arquivo**: `scripts/falhas/CUSTO.md` e `CUSTO.json` ao fim de cada rodada.

O valor é **estimado** pela tabela de preços interna (ou `LLM_PRICE_INPUT` / `LLM_PRICE_OUTPUT` / `LLM_PRICE_CACHE_READ`, em US$ por milhão de tokens). O provedor **Cursor não informa tokens**: essas chamadas aparecem como "não medidas".

### Orçamento

`QA_BUDGET_USD=5` pausa a rodada no **próximo checkpoint** quando o custo estimado chega em US$ 5. Para retomar, na F8 dê **Tab** até *Orçamento*, digite o novo valor (vírgula ou ponto; vazio = sem teto) e **Enter**. Depois, **Enter** em *Iniciar* retoma do checkpoint: o que já foi feito não é refeito. Também dá para editar `QA_BUDGET_USD` direto no `.env`. Com a rodada em andamento, orçamento e aprovações ficam só para leitura.

### Modelo por papel

| Variável | Usada em |
|----------|----------|
| `LLM_MODEL` | padrão para tudo |
| `LLM_MODEL_GERACAO` | geração de specs |
| `LLM_MODEL_BARATO` | triagem, corretor de trecho, massa e auditor (se o papel não tiver variável própria) |
| `LLM_MODEL_TRIAGEM`, `LLM_MODEL_CORRETOR`, `LLM_MODEL_LOGICA`, `LLM_MODEL_MASSA`, `LLM_MODEL_APROFUNDAR`, `LLM_MODEL_AUDITOR` | papel específico |

### O que reduz o custo

- **Cache de prompt no Claude**: skill, ferramentas e histórico ficam em cache e custam cerca de 10% nas voltas seguintes.
- **Leitura parcial**: `read_file` devolve até 300 linhas por vez; `read_json` lê só o pedaço de `ROTEIRO.json` / `MAPA-PERFIL.json` que interessa; `edit_file` troca um trecho em vez de reescrever o arquivo. Resultado de ferramenta limitado a 24 mil caracteres.
- **Pré-triagem sem LLM**: falha de rede, DNS, certificado, Chromium ausente, 502/503/504 ou credencial `E2E_*` vazia é classificada por regra (AMBIENTE / MASSA).
- **Sub-agentes**: cada US e cada correção trabalham com contexto pequeno, em vez de uma conversa única que cresce a rodada inteira.
- **Cursor**: um run que já começou não é repetido em erro de rede (antes era cobrado duas vezes).

### Usando chave da Anthropic (Claude)

```env
LLM_PROVIDER=anthropic
LLM_API_KEY=sk-ant-...
LLM_BASE_URL=https://api.anthropic.com/v1
LLM_MODEL=claude-sonnet-5-5
LLM_MODEL_BARATO=claude-haiku-5-5
```

A URL termina em **`/v1`** (número um). A ferramenta não envia mais `temperature` para o Claude: os modelos atuais recusam esse parâmetro com erro 400.

---

## Requisitos

| Item | Detalhe |
|------|---------|
| **Node.js** | ≥ 22.13 ([nodejs.org](https://nodejs.org)) |
| **Chave de API** | Chave de **usuário** Cursor ou API compatível OpenAI / Anthropic / OpenRouter / Groq. Chaves **Team Admin** do Cursor **não** funcionam. |
| **Aplicação** | URL acessível da sua máquina (inclui intranet/VPN). |
| **Login E2E** | Pelo menos uma conta (ou arquivo de credenciais). |
| **SO** | Windows, Linux ou macOS |

---

## Instalação

### Uma linha (recomendado)

**Windows — PowerShell:**
```powershell
irm https://raw.githubusercontent.com/ErickGomesSilva/qa-agent/main/install.ps1 | iex
```

**Linux / macOS:**
```bash
curl -fsSL https://raw.githubusercontent.com/ErickGomesSilva/qa-agent/main/install.sh | bash
```

O instalador:
- Baixa o código para `%LOCALAPPDATA%\qa-agent` (Windows) ou `~/.local/share/qa-agent` (Linux/macOS)
- Roda `npm install`
- Instala **Chromium** do Playwright
- Coloca `qaagent` no **PATH** do usuário
- No Windows, cria atalhos no Menu Iniciar

Abra um **terminal novo** e digite:
```bash
qaagent
```

**Pasta customizada** (antes do comando):
```powershell
# Windows
$env:QA_AGENT_HOME="D:\tools\qa-agent"
```
```bash
# Linux / macOS
export QA_AGENT_HOME=~/qa-agent
```

> **Confiança:** `| iex` / `| bash` executa código do GitHub. Leia [install.ps1](https://github.com/ErickGomesSilva/qa-agent/blob/main/install.ps1) e [install.sh](https://github.com/ErickGomesSilva/qa-agent/blob/main/install.sh) antes, ou clone o repo e rode `node instalar.mjs`.

### Já clonou o repositório?

| SO | Comando |
|----|---------|
| Windows | `.\instalar.ps1` ou `.\instalar.cmd` |
| Linux / macOS | `chmod +x instalar && ./instalar` |
| Qualquer | `node instalar.mjs` ou `npm run setup` |

### Desinstalar

Remove só o comando do PATH — **não apaga** `.env`, `data/` nem a pasta de instalação.

```powershell
# Windows
cd $env:LOCALAPPDATA\qa-agent; node desinstalar.mjs
```
```bash
# Linux / macOS
cd ~/.local/share/qa-agent && node desinstalar.mjs
```

---

## Atualizar

Rode **de novo** o mesmo one-liner de instalação (ou `node instalar.mjs` no clone). Ele baixa o código novo e **preserva** `.env` e `data/` (projetos, credenciais, settings).

Não misture a pasta de instalação (`%LOCALAPPDATA%\qa-agent`) com um clone git se você desenvolve no clone — o `qaagent` do PATH aponta para a pasta que o instalador configurou.

---

## Primeira rodada

1. Rode `qaagent` (TUI) ou `qaagent --plain` (modo texto).
2. **F1** — Cole a chave de API (Cursor ou outro provedor).
3. **F2** — Escolha o modelo (lista vem da API).
4. **F3** — Pasta local **ou** URL Git dos `.md` de US/CA (veja [origem dos requisitos](#origem-dos-requisitos-f3)). O **slug** vem do pai de `requisitos/` (local) ou do nome do repositório (remoto), ou `--project` / `QA_PROJECT`.
5. **F4** — URL da aplicação (`https://…`).
6. **F5** — Login(s): digite na TUI ou aponte arquivo `.md` / `.json`. Vários papéis = vários logins.
7. **F7** — Revise opções (etapa, grep `@executavel`, etc.). O idioma troca com **F12**, em qualquer tela.
8. **F8** — Enter em *Iniciar* para **iniciar a missão**. Orçamento e aprovações ficam na mesma tela (Tab).
9. Acompanhe a missão na F8; abra **F10** para ver o que o LLM está fazendo (tools/texto); ao terminar, **F9** para relatórios, matriz e **problemas**.

**Dica:** na F7, **Rodar tudo = SIM** liga k6, massa, jornada e navegador visível de uma vez.

---

## Origem dos requisitos (F3)

A F3 grava a **origem** dos `.md`. Na missão o agente clona/atualiza (se for Git) e copia para `data/projects/<slug>/requisitos/`.

| Tipo | Exemplo |
|------|---------|
| Pasta local | `D:\docs\Portal-Rural\requisitos` |
| GitHub | `https://github.com/org/repo/tree/main/docs/requisitos` |
| Gitea / Forgejo / Codeberg | `https://gitea.exemplo/org/repo/src/branch/main/requisitos` |
| Azure DevOps | `https://dev.azure.com/org/proj/_git/repo?path=/docs/requisitos&version=GBmain` |
| GitLab | `https://gitlab.com/grupo/app/-/tree/main/docs/us` |
| Bitbucket | `https://bitbucket.org/ws/app/src/main/requisitos` |
| Clone + pasta | `https://host/repo.git docs/requisitos` |
| SSH | `git@github.com:org/repo.git` |

Se a URL não tiver pasta, usa `requisitos/` no repo (se existir) ou a raiz. Clone em `data/cache/git/` (não vai ao Git); **refresh a cada missão**.

Repo **privado:** na F3, **Tab** no segundo campo e cole o token. A ferramenta grava `QA_GIT_TOKEN` no `.env` (não cole o PAT na URL). Enter com o campo vazio **mantém** o token já salvo. Git precisa estar no PATH.

---

## Interface TUI (F1–F10)

A TUI tem **4 telas**. O trilho do topo mostra cada uma com o seu atalho, e **F1–F10 continuam levando direto a cada aba**, como antes.

| Tela | Teclas | O que tem |
|------|--------|-----------|
| **Configurar** | F1–F7 | 5 estações (subtrilho abaixo do trilho das telas): **LLM** (F1 chave + F2 modelo), **F3 Requisitos**, **Alvo** (F4 URL + F5 logins), **F6 Notificar**, **F7 Opções** |
| **Missão** | F8 | Iniciar, **orçamento** e **aprovações**, checkpoints, custo e sub-agentes ao vivo |
| **Resultados** | F9 | Resumo da última rodada e as 5 visões ([F9 Resultados](#f9-resultados)) |
| **Feed** | F10 | Feed ao vivo do LLM ([F10 Agente](#f10-agente)) |

| Tecla | Aba | O que configura |
|-------|-----|-----------------|
| **F1** | Chave | Provedor (Cursor, OpenAI, Claude, OpenRouter, Groq, custom), URL base e API key |
| **F2** | Modelo | Lista de modelos da chave. Mesma estação da F1: o provedor é escolhido uma vez só, na F1 |
| **F3** | Requisitos | Pasta local **ou** URL Git; **Tab** = token de repo privado (fica no `.env` da ferramenta) |
| **F4** | URL | Endereço do sistema sob teste |
| **F5** | Login | 1–10 contas ou arquivo externo de credenciais. Mesma estação da F4 |
| **F6** | Webhook | Discord / Slack / Teams — avisa **bug confirmado na aplicação** (não erro de spec, massa, ambiente ou inconclusivo) |
| **F7** | Opções | Etapa, Refazer, rodar tudo, k6, massa, jornada, headed, seguir após PRODUTO, retestar quarentena, grep |
| **F8** | Missão | **Tab** percorre *Iniciar → Orçamento → Aprovar roteiro → Aprovar specs*. Enter em *Iniciar* roda a etapa da F7. **P**/Esc durante a rodada = pausar → CONTINUAR.md |
| **F9** | Resultados | Última rodada no topo · **1** relatórios · **2** matriz · **3** quarentena · **4** jornadas · **5** problemas |
| **F10** | Agente | Feed ao vivo do LLM (tools, texto, rounds, custo) · **● SESSÃO ATIVA** / **○ SESSÃO ENCERRADA** com duração |

### Estações fundidas (F1+F2 e F4+F5)

As duas seções aparecem no mesmo corpo, cada uma com o seu título (`▸` na seção em foco).

- **Tab** depois do último campo de uma seção entra na outra; **Shift+Tab** volta.
- **Enter** na chave (F1) valida e leva o foco para o modelo (F2). **Enter** na URL (F4) grava e leva o foco para os logins (F5).
- **F2** e **F5** continuam indo direto para a seção de baixo.

### Rolagem

Abas longas (F5, F7 e as listas da F9) rolam acompanhando o campo ou o item em foco. As linhas *↑ mais N linha(s) acima* e *↓ mais N linha(s) abaixo* mostram o que está fora da tela.

**Atalhos gerais**
- **Enter** — grava a seção em foco (na F8, em *Iniciar*, inicia a rodada).
- **Espaço** — alterna opções (F7) e aprovações (F8).
- **Tab** / **Shift+Tab** — próximo / anterior campo, atravessando as estações fundidas.
- **F12** — troca o idioma (PT-BR / EN-US) em qualquer tela.
- **Esc** — com a rodada parada, pergunta "Sair do QA Agent?" (Enter, S ou Y sai; outra tecla cancela). Durante a rodada, pausa no próximo checkpoint.
- **Ctrl+C** — sai na hora.
- **F10** — telemetria do agente; **↑↓** rola, **End** segue ao vivo, **C** limpa o feed.

Sem terminal interativo:
```bash
qaagent --plain
qaagent --plain --reconfigure
```

---

## Vários projetos

Cada produto fica numa pasta da ferramenta (specs e massa **não** se misturam):

`data/projects/<slug>/scripts/` — testes, massa, falhas, credenciais desse produto.

O `<slug>` vem de:

- pasta local dos requisitos (F3; pai de `requisitos/`), ou
- nome do **repositório** se a F3 for URL Git, ou
- `qaagent --project Nome`, ou
- `QA_PROJECT` no `.env`

Lista: `qaagent --projects`.

Instalação antiga em `data/workspace` continua válida **só** no projeto `default`, se essa pasta ainda existir.

---

## Limpar o que o agente gerou

`qaagent --clean` (ou `qaagent-clean`) apaga specs, relatórios em `falhas/`, massa gerada e a cópia de requisitos **do projeto atual**.

**Não** apaga `.env`, `data/settings.json` nem `credenciais.md`.

- `--all` — limpa todos os projetos + `data/runs`
- Sem TTY: `--yes`
- Com TTY: pede confirmação

---

## Triagem de falhas

Quando o Playwright falha, a **pré-triagem por regra** resolve primeiro os casos óbvios (rede, DNS, certificado, Chromium, credencial vazia) sem chamar o LLM. Nos demais, o agente LLM classifica em uma destas classes:

| Classe | Significado típico | Comportamento padrão |
|--------|-------------------|----------------------|
| **TESTE** | Locator, assert ou script incorreto | Reexecuta só o caso; se ainda falhar, o **corretor de trecho** corrige e a suíte **retoma** (até 5× por caso) |
| **PRODUTO** | Bug real na aplicação | Grava achado; **webhook** se configurado; pode **seguir** suíte (F7) |
| **MASSA** | Dado de teste faltando ou inválido | Pausa; use `qaagent-massa` ou `@massa` nos specs |
| **AMBIENTE** | URL, rede, serviço fora | Pausa; corrija infra |
| **INCONCLUSIVO** | Evidência insuficiente | Pausa; revisão humana |

### Retomada TESTE e quarentena

- Cada caso pode ser retomado até **`TESTE_RESUME_LIMIT`** vezes (padrão **5**, no `.env`).
- Ao esgotar o limite → status **★ NÃO FINALIZADO** → entra na **quarentena**.
- Casos em quarentena são **excluídos** das próximas rodadas até você ligar **Retestar quarentena** na F7.

### Seguir após PRODUTO

Com **`CONTINUE_ON_PRODUTO=true`** (F7 ou `.env`), um bug de produto **não para** a suíte inteira: o achado é gravado em `PRODUTO.json` e o Playwright continua com os demais casos.

---

## F9 Resultados

No topo da **F9** aparece o resumo da **última rodada desta sessão**: status, rodadas e números do Playwright, casos travados, achados de PRODUTO e custo estimado. A linha fica amarela quando há travados ou achados.

Abaixo, use **1–5** para trocar a visão:

| Tecla | Visão | Conteúdo |
|-------|-------|----------|
| **1** | Relatórios | `COBERTURA-RESUMO-*.md` — passou / falhou / pulou por rodada |
| **2** | Matriz | Rastreio US/CA/RN → status (passou, falhou, nunca rodou, ★, produto, N/A) |
| **3** | Quarentena | Casos ★ que esgotaram retomadas TESTE |
| **4** | Jornadas | Evidência da simulação de cliques (`JORNADA.md`) |
| **5** | Problemas | `PROBLEMAS.md` — bloqueios, produto, HTTP 4xx do mapa, CAs sem spec, stubs |

- **↑↓** escolhe o item; a lista rola para mantê-lo na tela.
- **Enter** abre o `.md` no visualizador padrão.
- **R** atualiza a lista.

Arquivos ficam em `data/projects/<slug>/scripts/falhas/` (local, não vai para o Git).

Se a rodada terminar em **erro fatal**, também aparece `FALHA-FATAL.md` (lista de relatórios / pasta `falhas/`).

---

## F10 Agente

Aba dedicada ao **andamento do LLM** (generate, lógica, triagem, massa, etc.) — distinta do quadro/log geral da F8.

**Indicadores de sessão:**
- **● SESSÃO ATIVA** (latão): o agente LLM está processando neste momento
- **○ SESSÃO ENCERRADA** (muted): última sessão terminou; duração exibida (ex: `✓ sessão agente encerrada (42s)`)

Cada fase (generate, lógica, triagem) é uma **sessão isolada** — inicia, processa, encerra. A animação visual pode continuar durante outras etapas (Playwright, crawlers), mas o agente LLM já foi descarregado.

| Controle | Efeito |
|----------|--------|
| **↑↓** / **PgUp/PgDn** | Rola o feed (sai do modo “seguir ao vivo”) |
| **End** | Volta a seguir o fim do feed |
| **Home** | Vai para o início |
| **C** | Limpa o feed |

O cabeçalho mostra provedor, modelo, papel, fase, contagem de tools, round, tempo e custo. Novas missões na F8 **zeram** o feed.

---

## Tags nos specs

O agente marca cada spec com tags Playwright:

| Tag | Significado |
|-----|-------------|
| `@executavel` | Pronto para rodar no grep padrão — assertiva o *Then* na UI |
| `@rascunho` | Stub incompleto; auditoria avisa ou rebaixa |
| `@massa` | Depende de dado em `dados.json` / setup de massa |
| `@sem-ui` | CA não assertável na UI (ex.: só backend) — honestamente marcado N/A |

Filtro padrão (F7 / `.env`):
```
PLAYWRIGHT_GREP=@executavel
```

Para rodar **todos** os testes, use grep vazio ou `-` na configuração.

---

## Massa, jornada e k6

### Massa de teste

- Arquivo: `data/projects/<slug>/scripts/massa/dados.json` (ou `dados.md`).
- Specs usam helpers `hasMassa()` / `getMassa()`.
- Gerar automaticamente: `qaagent-massa` ou F7 **massa = SIM**.
- Desbloquear CAs `@massa`: `qaagent-unblock`.

### Jornada (tour)

- Chromium **headed** que faz login e clica em controles visíveis (evita logout/excluir).
- Evidência: `scripts/falhas/JORNADA.md`.
- Comando: `qaagent-tour` ou F7 **jornada = SIM**.

> A jornada **não prova** todos os CAs — registra o que um usuário conseguiria abrir clicando. O spec asserta o critério. A jornada **não** substitui o mapa por perfil.

### k6 (carga HTTP)

- Roda **depois** que Playwright passa (se `K6_ENABLED=true`).
- Script padrão: `data/projects/<slug>/scripts/k6/smoke.js`.
- Instale k6 no SO: `winget install GrafanaLabs.k6` (Windows) ou [docs k6](https://grafana.com/docs/k6/latest/set-up/install-k6/).
- Comando: `qaagent-k6`.

---

## Comandos CLI

| Comando | Função |
|---------|--------|
| `qaagent` | TUI principal |
| `qaagent --help` | Ajuda |
| `qaagent --plain` | Modo texto (CI / sem TTY) |
| `qaagent --plain --reconfigure` | Refazer wizard de configuração |
| `qaagent --plain --audit-only` | Auditoria de cobertura (sem Playwright) |
| `qaagent --plain --deepen-stubs` | Agente reescreve specs `@rascunho` |
| `qaagent --plain --unblock-massa` | Tenta desbloquear CAs `@massa` |
| `qaagent --plain --tour` | Só jornada no navegador |
| `qaagent --plain --load-only` | Só k6 |
| `qaagent --project Nome` | Força o slug do projeto |
| `qaagent --projects` | Lista projetos em `data/projects/` |
| `qaagent --clean` | Apaga artefatos gerados do projeto atual |
| `qaagent --clean --all --yes` | Limpa todos os projetos + `data/runs` (sem prompt) |
| `qaagent-audit` | Auditoria standalone |
| `qaagent-deepen` | Aprofundar stubs |
| `qaagent-unblock` | Desbloquear massa |
| `qaagent-massa` | Gerar `dados.json` |
| `qaagent-tour` | Jornada standalone |
| `qaagent-k6` | k6 standalone |
| `qaagent-reports` | Listar relatórios COBERTURA-RESUMO |
| `qaagent-clean` | Mesmo que `qaagent --clean` |

### API HTTP (opcional)

```bash
npm run serve
```

- Escuta em `127.0.0.1:8787`.
- `POST /v1/runs` — corpo JSON com `requisitosPath`, `baseUrl`, credenciais.
- Defina `QA_AGENT_TOKEN` no `.env` para exigir `Authorization: Bearer …`.

---

## Pastas e artefatos

Após instalar ou clonar, a pasta de trabalho runtime é **`data/`** (gitignored):

```
data/
├── settings.json                 # preferências da TUI + slug ativo
├── .chromium-ok                  # Chromium já instalado
├── cache/git/                    # clones da F3 (URLs remotas)
├── runs/<id>/                    # log + playwright.json por rodada
└── projects/<slug>/
    ├── requisitos/               # cópia dos .md
    └── scripts/
        ├── tests/                # specs Playwright gerados
        ├── massa/                # dados.json, setups
        ├── k6/                   # smoke.js
        ├── falhas/               # relatórios, mapa, roteiro, problemas
        │   ├── MAPA-PERFIL.json
        │   ├── ROTEIRO.json
        │   ├── ESTADO.json             # checkpoints e unidades (v1.10)
        │   ├── CUSTO.md / CUSTO.json   # custo da rodada (v1.10)
        │   ├── cobertura-parts/        # cobertura por US antes do merge
        │   ├── PROBLEMAS.md
        │   ├── FALHA-FATAL.md / FALHA-FATAL.json
        │   ├── CONTINUAR.md / CONTINUAR.json
        │   ├── COBERTURA-RESUMO-*.md
        │   ├── MATRIZ.md / MATRIZ.json
        │   ├── QUARENTENA.md / QUARENTENA.json
        │   ├── PRODUTO.json
        │   └── JORNADA.md
        ├── escopo.json           # opcional: geral / focado
        ├── credenciais.md        # logins (local)
        └── .auth/                # sessão Playwright
```

Legado: `data/workspace/` só para o projeto `default`, se a pasta ainda existir.

Na **raiz** (clone ou pasta de instalação):
- `.env` — chaves e flags (copie de `.env.example`)
- `templates/` — modelos sincronizados para o workspace do projeto

---

## Segurança

**Nunca commite:**
- `.env` (inclui PAT de Git: `QA_GIT_TOKEN`, `GITHUB_TOKEN`, `AZURE_DEVOPS_PAT`, …)
- `data/`
- `credenciais.md` / `credenciais.json`
- `mcp.json`

O repositório inclui **`npm run security-check`** e hook **pre-commit** em clones git para bloquear commit acidental de segredos.

**Arquivo de credenciais** (exemplo):

```md
url: https://exemplo.com
autenticacao: email
email: qa@exemplo.com
senha: troque-me
```

O Playwright **não lê** esse arquivo diretamente nos specs — o orquestrador injeta variáveis `E2E_*` / `BASE_URL`.

Detalhes: [SECURITY.md](https://github.com/ErickGomesSilva/qa-agent/blob/main/SECURITY.md)

---

## Cobrança da API

- `CURSOR_API_KEY` / `LLM_API_KEY` consome **seu** plano (Cursor, OpenAI, etc.).
- **Geração de specs** e **triagem** usam o agente LLM (cobrável).
- **Mapa por perfil**, **Playwright** e **k6** rodam localmente — o mapa **não** usa LLM.
- Veja quanto cada rodada gastou em `scripts/falhas/CUSTO.md` e limite com `QA_BUDGET_USD`. Detalhes em [Custo](#custo).

---

## Perguntas frequentes

### Por que Playwright e não Cypress?

O QA Agent foi construído em torno do CLI Playwright, JSON de resultados, grep por tag e `playwright-core` para crawler/jornada. Não há suporte a Cypress hoje; trocar seria reescrever o orquestrador inteiro. Ver discussão no repositório.

### A chave Team Admin do Cursor funciona?

**Não.** Use chave de **usuário** em https://cursor.com/dashboard/settings/api-keys

### Posso testar URL interna?

**Sim.** Tudo roda na sua máquina — VPN e `localhost` funcionam.

### O agente “passa” teste que falhou?

**Não.** Só o Playwright decide pass/fail. O LLM classifica e pode corrigir **script de teste** (classe TESTE), não o produto.

### O crawl antigo (um login) ainda gera specs?

**Não.** Generate lê `ROTEIRO.json`. O mapa é **por cada login da F5**. A jornada headed é opcional e não dirige a geração.

### O que é ★ na matriz?

Caso que **esgotou** as retomadas TESTE (padrão 5) — vai para **quarentena** até retestar na F7.

### O mapa e o roteiro são sempre recriados?

**Não.** Se URL, F5, escopo e CAs não mudaram, a ferramenta **reutiliza** `MAPA-PERFIL.json` e `ROTEIRO.json` (fingerprint). Só os requisitos mudaram → refaz o roteiro sem novo crawl. Tecla **R** força mapa + roteiro + specs.

### O que é FALHA-FATAL.md?

Resumo automático quando a rodada **interrompe** (ex.: run do agente Cursor falhou após horas, sem Playwright). Diz onde parou, o que já tinha concluído e próximos passos. Também aparece no log da F8/CLI.

### O que é RETOMAR.md?

Guia gerado no **fim de qualquer rodada** (não só fatal): o que reaproveitar e o que fazer no próximo Enter. Sai na telemetria da F8 e na F9 (`[retomar]`). Ver [Como retomar](#como-retomar-retomarmd).

### Como pausar uma rodada no meio?

**P** ou **Esc** enquanto estiver **NO AR**. No próximo checkpoint grava `CONTINUAR.md`. Enter na F8 retoma. Detalhes em [Pausa e CONTINUAR.md](#pausa-e-continuarmd).

### Como atualizar o QA Agent?

Rode de novo o instalador one-liner — ele atualiza o código preservando `.env` e `data/`.

### Posso apontar requisitos num GitHub / Azure DevOps?

**Sim.** Na F3 cole a URL da pasta (ou `repo.git` + caminho). Precisa de **Git no PATH**. Repo privado: **Tab** no segundo campo da F3 e cole o PAT — a ferramenta grava no `.env`. Não cole o token na URL. Detalhes em [origem dos requisitos](#origem-dos-requisitos-f3).

### Como limpar specs velhos sem apagar logins?

`qaagent --clean` (confirma no TTY). Credenciais e `.env` permanecem.

### Quanto custou minha rodada?

Veja o cabeçalho da TUI, a F8 ou `scripts/falhas/CUSTO.md`. O valor é estimado; com o provedor Cursor os tokens não são informados.

### A rodada parou com "orçamento atingido". E agora?

Aumente `QA_BUDGET_USD` (ou deixe vazio) e dê **Enter** na F8. Ela retoma do checkpoint e não refaz as US já geradas.

### Claude devolve `messages HTTP 400` sobre `temperature`

Atualize para a v1.10.0 ou mais nova. A ferramenta não envia mais `temperature` para o Claude; nos outros provedores só envia se `LLM_TEMPERATURE` estiver definido.

### Onde reportar bugs?

https://github.com/ErickGomesSilva/qa-agent/issues

---

## Contribuir

- [CONTRIBUTING.md](https://github.com/ErickGomesSilva/qa-agent/blob/main/CONTRIBUTING.md)
- `npm run typecheck` e `npm test` antes de PR
- Strings da TUI em **pt-BR** e **en-US** (`src/i18n.ts`)

---

*Wiki mantida junto ao projeto QA Agent. Revisão: RETOMAR.md / telemetria «Como retomar» + indicador de sessão ativa/encerrada (v1.6.6).*
