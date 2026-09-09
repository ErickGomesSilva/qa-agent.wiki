# QA Agent — Wiki

**Requisitos entram. Playwright sai. O modelo tria a falha — não é o oráculo do teste.**

CLI local (TUI + modo texto) que transforma User Stories e Critérios de Aceite em specs Playwright, executa a suíte e classifica falhas com LLM.

---

## Documentação

| Página | Conteúdo |
|--------|----------|
| **[QA Agent](QA‐Agent)** | Guia completo: instalação, TUI, triagem, massa, matriz, quarentena, comandos |
| [Repositório no GitHub](https://github.com/ErickGomesSilva/qa-agent) | Código-fonte, issues, releases |
| [README (pt-BR)](https://github.com/ErickGomesSilva/qa-agent/blob/main/README.pt-BR.md) | Instalação rápida |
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

---

## Links rápidos

- Chave Cursor: https://cursor.com/dashboard/settings/api-keys
- Node.js: https://nodejs.org
- Licença: [MIT](https://github.com/ErickGomesSilva/qa-agent/blob/main/LICENSE)
