# 06 - Mapas com GeoJSON e TopoJSON

O GitHub pode renderizar arquivos GeoJSON e TopoJSON como mapas quando abertos diretamente no repositório. Em contextos Markdown compatíveis, também é possível usar blocos de código identificados como `geojson` ou `topojson`.

## Exemplo GeoJSON

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Ponto de demonstração"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-49.2733, -25.4284]
      }
    }
  ]
}
```

## Arquivo de demonstração

Abra `exemplo.geojson` diretamente no repositório para testar a visualização do mapa.

## Atenção às coordenadas

GeoJSON usa a ordem longitude, latitude em coordenadas geográficas. Os dados deste laboratório são demonstrativos, não uma rota de navegação.
