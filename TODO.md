# TODO, livro-ia-e-medicina

Livro do curso IA e Medicina (14 capítulos, edição de outubro de 2026), publicado como PDF na página de Releases do repositório. Parado desde 07/11/2026.

---

## STATUS ATUAL DO ROADMAP

### Concluido e deployado
- [x] **Livro IA e Medicina, edição de outubro de 2026** (commit `7426c52`, 17/10/2026)
- [x] **Links do livro apontados para a org iamed-cc** (commit `9f2d5b3`, PR #1, 07/11/2026; a branch docs/links-org-iamed-cc já está na main)

### EM PROGRESSO (parado aqui, para retomar)
- [ ] **Nada em andamento.** A main está limpa e sem capítulo com marcador CONFERIR.
  - **Como retomar:** `cd ~/Projetos/livro-ia-e-medicina && git status && python3 tools/build.py`

### PROXIMOS PASSOS NA ORDEM
- [ ] **Revisar as correções recebidas por issue** (a conferir: não consultei as issues nesta rodada). Fonte: README.md, seção Correções. Mudança de texto segue `docs/escrever-um-capitulo.md`.

---

## INFRA
- Build local: `python3 tools/build.py` (Python 3, playwright, pdfplumber e pypdf em `requirements.txt`; precisa de internet para as fontes). Saída em `dist/`, fora do git.
- Distribuição: PDF na página de Releases do GitHub (iamed-cc/livro-ia-e-medicina) e em app.iamed.cc/aulas, segundo o README.md.

## HISTORICO
- 2026-10-17: edição de outubro de 2026 (`7426c52`).
- 2026-11-07: links apontados para a org iamed-cc (`9f2d5b3`), depois da migração da org Medicina-IA.
- 2026-12-15: CLAUDE.md, TODO.md e BACKLOG.md criados pela auditoria de estrutura (lote A).
