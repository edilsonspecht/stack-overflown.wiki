# 04 - Diagramas Mermaid

O GitHub renderiza vários tipos de diagramas Mermaid em Markdown compatível.

## Fluxograma

```mermaid
flowchart TD
    A[Commit] --> B[Build]
    B --> C{Testes passaram?}
    C -->|Sim| D[Deploy em HOM]
    C -->|Não| E[Publicar logs]
    D --> F{Aprovação PROD?}
    F -->|Sim| G[Deploy em PROD]
    F -->|Não| H[Encerrar sem deploy]
```

## Diagrama de sequência

```mermaid
sequenceDiagram
    participant Dev as Desenvolvedor
    participant GH as GitHub
    participant CI as GitHub Actions
    Dev->>GH: Abre Pull Request
    GH->>CI: Dispara workflow
    CI-->>GH: Publica checks
    GH-->>Dev: Exibe resultado
```

## Gantt

```mermaid
gantt
    title Exemplo de ciclo de release
    dateFormat YYYY-MM-DD
    section Desenvolvimento
    Implementação :a1, 2026-01-01, 5d
    Testes         :a2, after a1, 3d
    section Release
    Homologação    :a3, after a2, 2d
    Produção       :a4, after a3, 1d
```

## Diagrama de classes

```mermaid
classDiagram
    class Workflow {
      +name
      +trigger
      +run()
    }
    class Job {
      +runsOn
      +steps
      +execute()
    }
    Workflow --> Job
```

## Limites

A versão do Mermaid e os tipos de diagrama suportados podem mudar. Se o diagrama não renderizar, confira a documentação oficial do GitHub e a sintaxe da versão em uso.
