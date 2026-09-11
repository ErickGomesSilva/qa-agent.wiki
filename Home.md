# QA Agent — Wiki

**Requisitos entram. Playwright sai. O modelo tria a falha — não é o oráculo do teste.**

CLI local (TUI + modo texto) que lê User Stories e Critérios de Aceite, **mapeia a UI por perfil de login**, gera specs Playwright, executa a suíte e classifica a primeira falha com LLM.

---

## Documentação

| Página | Conteúdo |
|--------|----------|
| **[QA Agent](QA‐Agent)** | Guia completo: instalação, F3 local ou Git remoto, TUI, mapa/roteiro, projetos, limpeza, triagem |
| [Repositório no GitHub](https://github.com/ErickGomesSilva/qa-agent) | Código-fonte, issues, releases |
| [README (pt-BR)](https://github.com/ErickGomesSilva/qa-agent/blob/main/README.pt-BR.md) | Instalação rápida |
| [README (EN)](https://github.com/ErickGomesSilva/qa-agent/blob/main/README.md) | Quick start (English) |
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

**v1.6.0:** reuso de mapa/roteiro por fingerprint; resumo automático em `FALHA-FATAL.md` em erro fatal.

---

## Links rápidos

- Chave Cursor: https://cursor.com/dashboard/settings/api-keys
- Node.js: https://nodejs.org
- Licença: [MIT](https://github.com/ErickGomesSilva/qa-agent/blob/main/LICENSE)
