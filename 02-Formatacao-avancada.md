# 02 - Formatação avançada

## Alertas do GitHub

> [!NOTE]
> Uma observação que complementa o texto.

> [!TIP]
> Uma dica para realizar uma tarefa melhor.

> [!IMPORTANT]
> Uma informação essencial para concluir a tarefa.

> [!WARNING]
> Uma condição que pode causar falha.

> [!CAUTION]
> Uma operação que exige cuidado.

## Tarefas

```markdown
- [x] Build
- [x] Testes unitários
- [ ] Análise de segurança
- [ ] Aprovação para produção
```

## Conteúdo expansível

<details>
<summary>Mostrar logs detalhados</summary>

```text
Run build
Gradle task :app:assembleDebug
BUILD SUCCESSFUL
```

O conteúdo pode conter Markdown, imagens e blocos de código.

</details>

## Comentário HTML invisível na renderização

<!-- TODO: esse comentário não aparece no conteúdo renderizado, mas continua no arquivo-fonte. -->

## Texto subscrito e sobrescrito

H<sub>2</sub>O

x<sup>2</sup>

## Emojis

:rocket: :white_check_mark: :warning: :construction:

## Observações

- O suporte a HTML é limitado e sanitizado pelo GitHub.
- Não use comentários HTML para esconder segredos.
- A sintaxe de alertas é uma extensão do GitHub Flavored Markdown.
