# 07 - Modelos 3D no GitHub

O GitHub suporta visualização de modelos STL. Há duas experiências diferentes:

1. **Arquivo `.stl` no repositório:** abra o arquivo diretamente para acessar o visualizador 3D.
2. **Bloco `stl` em Markdown:** o GitHub também pode renderizar ASCII STL em blocos de código compatíveis.

## STL inline: exemplo de pirâmide triangular

```stl
solid tetrahedron
  facet normal 0 0 -1
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 0 1 0
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0
      vertex 0 1 0
      vertex 0 0 1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0 0
      vertex 0 0 1
      vertex 1 0 0
    endloop
  endfacet
  facet normal 1 1 1
    outer loop
      vertex 1 0 0
      vertex 0 1 0
      vertex 0 0 1
    endloop
  endfacet
endsolid tetrahedron
```

## Arquivo 3D

Abra `modelo-cubo.stl` diretamente no repositório principal para testar o visualizador de arquivo. No visualizador, tente girar, deslocar e aproximar o modelo.

## Limitações importantes

- O visualizador de arquivo do GitHub aceita STL e arquivos grandes demais podem não ser exibidos; a documentação indica limite de 10 MB para esse visualizador.
- A visualização exige suporte a WebGL no navegador.
- Um arquivo STL colocado na Wiki pode não receber a mesma experiência de visualização que ao abrir o arquivo diretamente no repositório principal.
- Para modelos mais complexos ou formatos como GLB/GLTF, use um visualizador externo ou uma aplicação web própria; não presuma que o GitHub renderize esses formatos como STL.
