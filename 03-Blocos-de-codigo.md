# 03 - Blocos de código

Use três crases e o identificador da linguagem para obter realce de sintaxe.

## Bash

```bash
git status
git add .
git commit -m "docs: update wiki"
git push
```

## YAML - GitHub Actions

```yaml
name: Validate

on:
  pull_request:
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run validation
        run: echo "Validation started"
```

## JSON

```json
{
  "application": "mobile",
  "environment": "homologation",
  "securityChecks": true
}
```

## PowerShell

```powershell
$ErrorActionPreference = "Stop"
Write-Host "Validando pipeline"
```

## Mostrar crases dentro de um exemplo

Use quatro crases externas para documentar um bloco que contém três crases:

````markdown
```bash
echo "Hello"
```
````

## Experimento

Troque o identificador da linguagem para `python`, `yaml`, `json`, `bash`, `powershell`, `javascript` ou `sql` e observe as diferenças de cores.
