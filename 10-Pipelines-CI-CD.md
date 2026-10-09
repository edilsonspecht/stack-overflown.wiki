# 10 - Documentação de pipelines CI/CD

Use esta página como modelo para documentar um workflow real.

## Objetivo

Explique o que o pipeline faz, quando executa e qual artefato produz.

## Gatilhos

| Evento | Comportamento esperado |
|---|---|
| `pull_request` | Validar a alteração |
| `push` em `main` | Validar a integração |
| `workflow_dispatch` | Execução manual, se habilitada |

## Fluxo

```mermaid
flowchart TD
    A[Checkout] --> B[Build]
    B --> C[Testes]
    C --> D[SonarQube]
    D --> E[Scans de segurança]
    E --> F{Tudo passou?}
    F -->|Sim| G[Publicar artefato]
    F -->|Não| H[Coletar logs e classificar falha]
```

## Variáveis e segredos

| Nome | Tipo | Finalidade |
|---|---|---|
| `FORTIFY_ENABLED` | Variável | Habilitar ou desabilitar a etapa conforme a política |
| `CHECKMARX_ENABLED` | Variável | Habilitar ou desabilitar a análise |
| `MEND_ENABLED` | Variável | Habilitar ou desabilitar a análise |

> [!CAUTION]
> Nunca publique valores de secrets, tokens, credenciais, certificados privados ou dados sensíveis em Markdown, logs ou exemplos.

## Procedimento de falha

1. Identifique o job e o step que falhou.
2. Preserve o log e o contexto da execução.
3. Diferencie erro de código, teste, configuração, dependência externa e infraestrutura.
4. Registre evidências, sem expor segredos.
5. Documente a correção e o modo de prevenção.

## Histórico

| Data | Alteração | Responsável |
|---|---|---|
| AAAA-MM-DD | Descrever alteração | @usuario |
