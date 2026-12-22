# livro-ia-e-medicina

## Estado e turno da noite
- Estado: ler TODO.md (EM PROGRESSO, depois PROXIMOS PASSOS NA ORDEM) e BACKLOG.md na raiz antes de agir. A /stop atualiza o TODO.md.
- Turno da noite (/night-review): branch noite/AAAA-MM-DD, relatório NOITE-AAAA-MM-DD.md na raiz, só commit local.
- Push de branch própria e PR em rascunho, quando o Fabiano pediu o trabalho: ok. Push na main, merge, deploy, publicação e envio externo: só com ok explícito dele (no turno da noite, nada disso).
- Segredo, .env e dado de paciente nunca entram em TODO, BACKLOG, CLAUDE.md ou relatório.

## Sobre
Livro do curso IA e Medicina do IA.med: 14 capítulos (Aulas 00 a 13), HTML que vira PDF. Repositório público (org iamed-cc), texto e figuras em CC BY-NC-SA 4.0 e código em MIT. Regras de texto e de marcação em `docs/escrever-um-capitulo.md`: nenhum número, estudo ou citação sem fonte conferida.

## Comandos
- `pip install -r requirements.txt`
- `playwright install chromium`
- `python3 tools/build.py`: gera `dist/IAmed-Curso-IA-e-Medicina.pdf`. Precisa de internet (fontes do Google Fonts). Recusa gerar o PDF se algum capítulo tiver marcador CONFERIR.

## Estrutura
- `cap/capNN.html`: capítulos. `cap/glosNN.json`: glossário por aula. `cap/refs.json`: referências.
- `fig/aulaNN/`: figuras (slides das aulas em PNG).
- `ebook.css`: design das páginas (A4).
- `tools/build.py`: monta o HTML e gera o PDF. `dist/` e `ebook.html` ficam fora do git.
- `docs/escrever-um-capitulo.md`: como escrever ou corrigir um capítulo.
