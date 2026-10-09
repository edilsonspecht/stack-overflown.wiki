# GitHub Wiki Lab

Um laboratório prático para explorar recursos de documentação e renderização do GitHub.

> [!TIP]
> Abra cada página no GitHub para ver a renderização. Alguns recursos só funcionam em páginas Markdown do GitHub; outros exigem que o arquivo seja aberto diretamente no repositório.

## Roteiro

| Página | O que explorar |
|---|---|
| [01 - Markdown básico](01-Markdown-basico) | Títulos, listas, links, imagens, tabelas |
| [02 - Formatação avançada](02-Formatacao-avancada) | Alertas, tarefas, conteúdo expansível, HTML permitido |
| [03 - Código](03-Blocos-de-codigo) | Syntax highlighting e exemplos de workflows |
| [04 - Mermaid](04-Mermaid) | Fluxogramas, sequência, Gantt, classes |
| [05 - Matemática](05-Matematica) | LaTeX e equações |
| [06 - Mapas](06-Mapas) | GeoJSON e TopoJSON |
| [07 - 3D](07-Modelos-3D) | STL em bloco Markdown e arquivo STL |
| [08 - Arquivos ricos](08-Arquivos-ricos) | SVG, CSV, PDF, Jupyter Notebook |
| [09 - GitHub colaborativo](09-Recursos-GitHub) | Menções, Issues, PRs, commits, checklists |
| [10 - Exemplos para pipelines](10-Pipelines-CI-CD) | Documentação de CI/CD |
| [11 - Limites e compatibilidade](11-Limites-e-compatibilidade) | O que funciona onde |
| [12 - Desafio prático](12-Desafio-pratico) | Exercícios para validar o aprendizado |

## Atenção: Wiki versus repositório

A Wiki é ótima para páginas Markdown, tabelas, alertas, Mermaid e expressões matemáticas. Já visualizadores de arquivos como STL, CSV, GeoJSON, SVG, PDF e notebooks normalmente são explorados abrindo o arquivo correspondente no repositório. Um bloco `stl` dentro de Markdown pode renderizar um modelo 3D no GitHub, mas não é o mesmo que incorporar qualquer visualizador web arbitrário.

## Como instalar este laboratório

1. Crie ou abra um repositório no GitHub.
2. Habilite **Settings → Features → Wikis**, se necessário.
3. Abra a aba **Wiki** e crie a primeira página.
4. Para importar todas as páginas por Git, abra a Wiki e clone o repositório Git da Wiki.
5. Copie os arquivos `.md` para o repositório da Wiki, faça `git add`, `git commit` e `git push`.
6. Para testar arquivos como `modelo-cubo.stl`, `exemplo.geojson`, `dados.csv` e `exemplo.svg`, mantenha-os também no repositório principal e abra-os diretamente no GitHub.

O nome dos arquivos Markdown vira o título das páginas da Wiki. O arquivo `Home.md` corresponde à página inicial.
