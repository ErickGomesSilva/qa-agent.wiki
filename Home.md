# QA Agent — Wiki

**Requisitos entram. Playwright sai. O modelo tria a falha — não é o oráculo do teste.**

CLI local (TUI + modo texto) que lê User Stories e Critérios de Aceite, **mapeia a UI por perfil de login**, gera specs Playwright, executa a suíte e classifica a primeira falha com LLM.

---

## Documentação

| Página | Conteúdo |
|--------|----------|
| **[QA Agent](QA‐Agent)** | Guia completo: instalação, F3 local ou Git remoto, TUI, mapa/roteiro, checkpoints, sub-agentes, custo, projetos, limpeza, triagem |
| [Repositório no GitHub](https://github.com/ErickGomesSilva/qa-agent) | Código-fonte, issues, releases |
| [README (pt-BR)](https://github.com/ErickGomesSilva/qa-agent/blob/main/README.pt-BR.md) | Instalação rápida |
| [README (EN)](https://github.com/ErickGomesSilva/qa-agent/blob/main/README.md) | Quick start (English) |
| [CHANGELOG](https://github.com/ErickGomesSilva/qa-agent/blob/main/CHANGELOG.md) | O que mudou em cada versão |
| [SECURITY](https://github.com/ErickGomesSilva/qa-agent/blob/main/SECURITY.md) | Segredos e política de segurança |
| [CONTRIBUTING](https://github.com/ErickGomesSilva/qa-agent/blob/main/CONTRIBUTING.md) | Como contribuir |

---

## Instalação em uma linha

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/ErickGomesSilva/qa-agent/main/install.ps1 | iex
```

**Linux / macOS:**
```bash
curl -fsSL https://raw.githubusercontent.com/ErickGomesSilva/qa-agent/main/install.sh | bash
```

Requisito: **Node.js ≥ 22.13**. Depois, abra um terminal novo e rode `qaagent`.

**Atualizar:** rode o mesmo comando. O instalador baixa o código novo e **preserva** `.env` e `data/`.

**v1.10.0:** custo medido por fase e sub-agente (`CUSTO.md`, orçamento `QA_BUDGET_USD`), checkpoints explícitos na F8 (`ESTADO.json`), geração por US em sub-agentes, corretor de trecho, cache de prompt no Claude e correção do erro 400 de `temperature`. Veja [Checkpoints](QA‐Agent#checkpoints-sub-agentes-e-retomada) e [Custo](QA‐Agent#custo).

**Próxima versão (em revisão no [PR #1](https://github.com/ErickGomesSilva/qa-agent/pull/1)):** a TUI passa a ter 4 telas: Configurar (F1–F7), Missão (F8), Resultados (F9) e Feed (F10). F1+F2 e F4+F5 viram uma estação só, orçamento e aprovações passam a ser editados na F8, o idioma vai para a F12 e o Esc pede confirmação para sair. F1–F10 continuam iguais. Veja [Interface TUI](QA‐Agent#interface-tui-f1f10).

---

## Links rápidos

- Chave Cursor: https://cursor.com/dashboard/settings/api-keys
- Node.js: https://nodejs.org
- Licença: [MIT](https://github.com/ErickGomesSilva/qa-agent/blob/main/LICENSE)
