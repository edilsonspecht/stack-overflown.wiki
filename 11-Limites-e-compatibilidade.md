# 11 - Limites e compatibilidade

Nem todo recurso que funciona no repositório funciona da mesma forma na Wiki, em comentários, Issues, Discussions ou Pull Requests.

| Recurso | Wiki Markdown | Arquivo no repositório | Observação |
|---|---|---|---|
| Títulos, listas e tabelas | Sim | Sim | Markdown básico |
| Alertas `[!NOTE]` etc. | Sim, em contextos suportados | Sim | Recurso GitHub |
| Mermaid | Sim, em contextos compatíveis | Sim | A sintaxe/versão pode limitar |
| Matemática LaTeX | Sim | Sim | Em contextos compatíveis |
| GeoJSON/TopoJSON | Bloco compatível em Markdown | Visualizador do arquivo | Teste ambos |
| STL 3D | Bloco ASCII STL pode renderizar | Visualizador `.stl` | Experiência mais previsível ao abrir arquivo |
| CSV/TSV | Não como tabela de arquivo interativa embutida | Visualizador de dados | Abra o arquivo |
| Jupyter Notebook | Não como notebook executável embutido | Renderização do `.ipynb` | GitHub mostra conteúdo, não executa notebook |
| HTML arbitrário / JavaScript | Restrito | Restrito | GitHub sanitiza conteúdo; não é um host livre para scripts |

## Fontes oficiais

- [Sintaxe básica](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Formatação avançada](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting)
- [Criar diagramas](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [Trabalhar com arquivos sem código](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files)

Consulte a documentação oficial se um recurso não renderizar como esperado, pois o suporte pode variar conforme a superfície do GitHub.
