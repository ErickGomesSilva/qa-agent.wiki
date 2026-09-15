# QA Agent

> **Requisitos entram. Playwright sai. O modelo tria a falha — não é o oráculo do teste.**

O **QA Agent** é uma ferramenta de linha de comando que roda **na sua máquina**. Ela lê documentos de requisitos (User Stories e Critérios de Aceite em Markdown), **mapeia a UI com Playwright por cada login da F5**, cruza isso com os requisitos em `ROTEIRO.json`, gera ou atualiza specs **Playwright**, executa testes E2E e, quando algo falha, usa um **LLM** para **classificar** a causa — sem substituir o Playwright como fonte da verdade sobre pass/fail.

**Versão atual:** 1.6.6 · **Licença:** MIT · **Repositório:** https://github.com/ErickGomesSilva/qa-agent

---

## Sumário

1. [Para quem é](#para-quem-é)
2. [Princípios importantes](#princípios-importantes)
3. [O que a ferramenta faz](#o-que-a-ferramenta-faz)
4. [Fluxo de uma rodada](#fluxo-de-uma-rodada)
5. [Mapa por perfil e roteiro](#mapa-por-perfil-e-roteiro)
6. [Requisitos](#requisitos)
7. [Instalação](#instalação)
8. [Atualizar](#atualizar)
9. [Primeira rodada](#primeira-rodada)
10. [Origem dos requisitos (F3)](#origem-dos-requisitos-f3)
11. [Interface TUI (F1–F10)](#interface-tui-f1f10)
12. [Vários projetos](#vários-projetos)
13. [Limpar o que o agente gerou](#limpar-o-que-o-agente-gerou)
14. [Triagem de falhas](#triagem-de-falhas)
15. [F9 Consulta](#f9-consulta)
16. [F10 Agente](#f10-agente)
17. [Tags nos specs](#tags-nos-specs)
18. [Massa, jornada e k6](#massa-jornada-e-k6)
19. [Comandos CLI](#comandos-cli)
20. [Pastas e artefatos](#pastas-e-artefatos)
21. [Segurança](#segurança)
22. [Cobrança da API](#cobrança-da-api)
23. [Perguntas frequentes](#perguntas-frequentes)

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
  D --> E[Agente gera / atualiza specs]
  E --> F[Auditoria]
  F --> G[Jornada / massa opcional]
  G --> H[Playwright max-failures=1]
  H -->|Passou tudo| I[k6 opcional]
  H -->|Falhou| J[Agente tria]
  J --> K{Classe?}
  K -->|TESTE| L[Corrige locator?]
  L -->|Sim| H
  L -->|Não / limite| M[Quarentena ★]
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
- Esc **só sai do TUI** quando a rodada **não** está rodando. **Ctrl+C** encerra o processo.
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
7. **F7** — Revise opções (grep `@executavel`, idioma, etc.).
8. **F8** — Enter para **iniciar a missão**.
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

| Tecla | Aba | O que configura |
|-------|-----|-----------------|
| **F1** | Chave | Provedor + API key (Cursor, OpenAI, Claude, OpenRouter, Groq, custom) |
| **F2** | Modelo | Modelo LLM para geração e triagem |
| **F3** | Requisitos | Pasta local **ou** URL Git; **Tab** = token de repo privado (fica no `.env` da ferramenta) |
| **F4** | URL | Endereço do sistema sob teste |
| **F5** | Login | 1–10 contas ou arquivo externo de credenciais |
| **F6** | Webhook | Discord / Slack / Teams — avisa **bug confirmado na aplicação** (não erro de spec, massa, ambiente ou inconclusivo) |
| **F7** | Opções | Rodar tudo, k6, massa, jornada, headed, grep, idioma, seguir após PRODUTO, retestar quarentena |
| **F8** | Missão | Inicia rodada + telemetria. **R** = regenerar specs+mapa. **P**/Esc = pausar → CONTINUAR.md |
| **F9** | Consulta | **1** relatórios · **2** matriz · **3** quarentena · **4** jornadas · **5** problemas |
| **F10** | Agente | Feed ao vivo do LLM (tools, texto, rounds) · **● SESSÃO ATIVA** / **○ SESSÃO ENCERRADA** com duração |

**Atalhos gerais**
- **Enter** — grava a aba atual (na F8, inicia rodada).
- **Espaço** — alterna opções booleanas (F7).
- **Tab** — próximo campo.
- **Esc** — aborta / sai.
- **R** — regenerar specs (na missão).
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

Quando o Playwright falha, o agente LLM classifica em uma destas classes:

| Classe | Significado típico | Comportamento padrão |
|--------|-------------------|----------------------|
| **TESTE** | Locator, assert ou script incorreto | Tenta corrigir e **retoma** a suíte (até 5× por caso) |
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

## F9 Consulta

Na aba **F9**, use **1–5** para trocar a visão:

| Tecla | Visão | Conteúdo |
|-------|-------|----------|
| **1** | Relatórios | `COBERTURA-RESUMO-*.md` — passou / falhou / pulou por rodada |
| **2** | Matriz | Rastreio US/CA/RN → status (passou, falhou, nunca rodou, ★, produto, N/A) |
| **3** | Quarentena | Casos ★ que esgotaram retomadas TESTE |
| **4** | Jornadas | Evidência da simulação de cliques (`JORNADA.md`) |
| **5** | Problemas | `PROBLEMAS.md` — bloqueios, produto, HTTP 4xx do mapa, CAs sem spec, stubs |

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

O cabeçalho mostra provedor, modelo, fase, contagem de tools, round e tempo. Novas missões na F8 **zeram** o feed.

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

### Onde reportar bugs?

https://github.com/ErickGomesSilva/qa-agent/issues

---

## Contribuir

- [CONTRIBUTING.md](https://github.com/ErickGomesSilva/qa-agent/blob/main/CONTRIBUTING.md)
- `npm run typecheck` e `npm test` antes de PR
- Strings da TUI em **pt-BR** e **en-US** (`src/i18n.ts`)

---

*Wiki mantida junto ao projeto QA Agent. Revisão: RETOMAR.md / telemetria «Como retomar» + indicador de sessão ativa/encerrada (v1.6.6).*
