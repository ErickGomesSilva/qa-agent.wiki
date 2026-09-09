# QA Agent

> **Requisitos entram. Playwright sai. O modelo tria a falha — não é o oráculo do teste.**

O **QA Agent** é uma ferramenta de linha de comando que roda **na sua máquina**. Ela lê documentos de requisitos (User Stories e Critérios de Aceite em Markdown), gera ou atualiza specs **Playwright**, executa testes E2E e, quando algo falha, usa um **LLM** para **classificar** a causa — sem substituir o Playwright como fonte da verdade sobre pass/fail.

**Versão atual:** 1.5.0 · **Licença:** MIT · **Repositório:** https://github.com/ErickGomesSilva/qa-agent

---

## Sumário

1. [Para quem é](#para-quem-é)
2. [Princípios importantes](#princípios-importantes)
3. [O que a ferramenta faz](#o-que-a-ferramenta-faz)
4. [Fluxo de uma rodada](#fluxo-de-uma-rodada)
5. [Requisitos](#requisitos)
6. [Instalação](#instalação)
7. [Primeira rodada](#primeira-rodada)
8. [Interface TUI (F1–F9)](#interface-tui-f1f9)
9. [Triagem de falhas](#triagem-de-falhas)
10. [F9 Consulta](#f9-consulta)
11. [Tags nos specs](#tags-nos-specs)
12. [Massa, jornada e k6](#massa-jornada-e-k6)
13. [Comandos CLI](#comandos-cli)
14. [Pastas e artefatos](#pastas-e-artefatos)
15. [Segurança](#segurança)
16. [Cobrança da API](#cobrança-da-api)
17. [Perguntas frequentes](#perguntas-frequentes)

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
| **Honestidade de cobertura** | Specs `@rascunho`, `@massa` e `@sem-ui` existem para marcar o que **não** está pronto para assertar. |
| **Segredos locais** | Chaves de API e logins ficam em `.env` e `data/` — nunca no Git. |
| **Primeira falha para** | `--max-failures=1`: uma falha por vez, triagem focada, retomada controlada. |

---

## O que a ferramenta faz

1. **Lê** pasta de requisitos (US / CA em Markdown).
2. **Gera** specs Playwright (via agente LLM + skill de QA E2E).
3. **Explora** a UI (crawler de links + mapa de tela).
4. **Opcional:** gera **massa** de teste (`dados.json`), simula **jornada** com cliques reais, roda **k6** após Playwright.
5. **Executa** Playwright com filtro por tag (`@executavel` por padrão).
6. **Na falha:** agente classifica → TESTE / PRODUTO / MASSA / AMBIENTE / INCONCLUSIVO.
7. **Retoma** a suíte quando for falha de teste corrigível; **segue** após PRODUTO se configurado; **quarentena** casos que esgotam retomadas.

---

## Fluxo de uma rodada

```mermaid
flowchart TD
  A[F8 Missão] --> B{Specs existem?}
  B -->|Não| C[Agente gera Playwright]
  B -->|Sim| D[Sync / auditoria]
  C --> D
  D --> E[Exploração UI opcional]
  E --> F[Jornada / massa opcional]
  F --> G[Playwright max-failures=1]
  G -->|Passou tudo| H[k6 opcional]
  G -->|Falhou| I[Agente tria]
  I --> J{Classe?}
  J -->|TESTE| K[Corrige locator?]
  K -->|Sim| G
  K -->|Não / limite| L[Quarentena ★]
  J -->|PRODUTO| M[Grava achado + webhook?]
  M --> N{Seguir suíte?}
  N -->|Sim| G
  N -->|Não| O[Pausa]
  J -->|MASSA / AMBIENTE / INCONCLUSIVO| O
  H --> P[Relatórios F9]
  L --> P
  O --> P
```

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

## Primeira rodada

1. Rode `qaagent` (TUI) ou `qaagent --plain` (modo texto).
2. **F1** — Cole a chave de API (Cursor ou outro provedor).
3. **F2** — Escolha o modelo (lista vem da API).
4. **F3** — Caminho da pasta com requisitos (`.md` com US/CA).
5. **F4** — URL da aplicação (`https://…`).
6. **F5** — Login(s): digite na TUI ou aponte arquivo `.md` / `.json`.
7. **F7** — Revise opções (grep `@executavel`, idioma, etc.).
8. **F8** — Enter para **iniciar a missão**.
9. Acompanhe telemetria na F8; ao terminar, **F9** para relatórios e matriz.

**Dica:** na F7, **Rodar tudo = SIM** liga k6, massa, jornada e navegador visível de uma vez.

---

## Interface TUI (F1–F9)

| Tecla | Aba | O que configura |
|-------|-----|-----------------|
| **F1** | Chave | Provedor + API key (Cursor, OpenAI, Claude, OpenRouter, Groq, custom) |
| **F2** | Modelo | Modelo LLM para geração e triagem |
| **F3** | Requisitos | Pasta com documentos US/CA |
| **F4** | URL | Endereço do sistema sob teste |
| **F5** | Login | 1–10 contas ou arquivo externo de credenciais |
| **F6** | Webhook | Discord / Slack / Teams — dispara só em **PRODUTO** |
| **F7** | Opções | Rodar tudo, k6, massa, jornada, headed, grep, idioma, seguir após PRODUTO, retestar quarentena |
| **F8** | Missão | Inicia rodada + telemetria ao vivo |
| **F9** | Consulta | Relatórios, matriz, quarentena, jornadas |

**Atalhos gerais**
- **Enter** — grava a aba atual (na F8, inicia rodada).
- **Espaço** — alterna opções booleanas (F7).
- **Tab** — próximo campo.
- **Esc** — aborta / sai.
- **R** — regenerar specs (na missão).

Sem terminal interativo:
```bash
qaagent --plain
qaagent --plain --reconfigure
```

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

Na aba **F9**, use **1–4** para trocar a visão:

| Tecla | Visão | Conteúdo |
|-------|-------|----------|
| **1** | Relatórios | `COBERTURA-RESUMO-*.md` — passou / falhou / pulou por rodada |
| **2** | Matriz | Rastreio US/CA/RN → status (passou, falhou, nunca rodou, ★, produto, N/A) |
| **3** | Quarentena | Casos ★ que esgotaram retomadas TESTE |
| **4** | Jornadas | Evidência da simulação de cliques (`JORNADA.md`) |

- **Enter** abre o `.md` no visualizador padrão.
- **R** atualiza a lista.

Arquivos ficam em `data/workspace/scripts/falhas/` (local, não vai para o Git).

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

- Arquivo: `data/workspace/scripts/massa/dados.json` (ou `dados.md`).
- Specs usam helpers `hasMassa()` / `getMassa()`.
- Gerar automaticamente: `qaagent-massa` ou F7 **massa = SIM**.
- Desbloquear CAs `@massa`: `qaagent-unblock`.

### Jornada (tour)

- Chromium **headed** que faz login e clica em controles visíveis (evita logout/excluir).
- Evidência: `scripts/falhas/JORNADA.md`.
- Comando: `qaagent-tour` ou F7 **jornada = SIM**.

> A jornada **não prova** todos os CAs — registra o que um usuário conseguiria abrir clicando. O spec asserta o critério.

### k6 (carga HTTP)

- Roda **depois** que Playwright passa (se `K6_ENABLED=true`).
- Script padrão: `data/workspace/scripts/k6/smoke.js`.
- Instale k6 no SO: `winget install GrafanaLabs.k6` (Windows) ou [docs k6](https://grafana.com/docs/k6/latest/set-up/install-k6/).
- Comando: `qaagent-k6`.

---

## Comandos CLI

| Comando | Função |
|---------|--------|
| `qaagent` | TUI principal |
| `qaagent --plain` | Modo texto (CI / sem TTY) |
| `qaagent --plain --reconfigure` | Refazer wizard de configuração |
| `qaagent --plain --audit-only` | Auditoria de cobertura (sem Playwright) |
| `qaagent --plain --deepen-stubs` | Agente reescreve specs `@rascunho` |
| `qaagent --plain --unblock-massa` | Tenta desbloquear CAs `@massa` |
| `qaagent --plain --tour` | Só jornada no navegador |
| `qaagent --plain --load-only` | Só k6 |
| `qaagent-audit` | Auditoria standalone |
| `qaagent-deepen` | Aprofundar stubs |
| `qaagent-unblock` | Desbloquear massa |
| `qaagent-massa` | Gerar `dados.json` |
| `qaagent-tour` | Jornada standalone |
| `qaagent-k6` | k6 standalone |
| `qaagent-reports` | Listar relatórios COBERTURA-RESUMO |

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
├── settings.json              # preferências da TUI
├── runs/<id>/                 # log + playwright.json por rodada
└── workspace/
    └── scripts/
        ├── tests/             # specs Playwright gerados
        ├── massa/             # dados.json, setups
        ├── k6/                # smoke.js
        ├── falhas/            # relatórios, matriz, quarentena
        │   ├── COBERTURA-RESUMO-*.md
        │   ├── MATRIZ.md / MATRIZ.json
        │   ├── QUARENTENA.md / QUARENTENA.json
        │   ├── PRODUTO.json
        │   └── JORNADA.md
        ├── credenciais.md     # logins (local)
        └── .auth/             # sessão Playwright
```

Na **raiz do projeto** (ou pasta de instalação):
- `.env` — chaves e flags (copie de `.env.example`)
- `templates/` — modelos sincronizados para `data/workspace/`

---

## Segurança

**Nunca commite:**
- `.env`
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
- **Playwright** e **k6** rodam localmente — sem custo de API por execução.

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

### O que é ★ na matriz?

Caso que **esgotou** as retomadas TESTE (padrão 5) — vai para **quarentena** até retestar na F7.

### Como atualizar o QA Agent?

Rode de novo o instalador one-liner — ele atualiza o código preservando `.env` e `data/`.

### Onde reportar bugs?

https://github.com/ErickGomesSilva/qa-agent/issues

---

## Contribuir

- [CONTRIBUTING.md](https://github.com/ErickGomesSilva/qa-agent/blob/main/CONTRIBUTING.md)
- `npm run typecheck` antes de PR
- Strings da TUI em **pt-BR** e **en-US** (`src/i18n.ts`)

---

*Wiki mantida junto ao projeto QA Agent. Última revisão alinhada à v1.5.0.*
