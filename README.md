# ClimateEU PT: projeções climáticas regionais

**Demo:** https://drodrigues704-coder.github.io/ClimateEU_PT_showcase/

Atlas de indicadores climáticos para **Portugal Continental**, a partir do
downscaling estatístico **ClimateEU** (média de um ensemble de 8 GCMs CMIP6,
grelha Albers Equal Area 1 km).

Este repositório é a **demonstração pública**. Tem o frontend da app e os
resultados já calculados, por isso corre sem servidor (GitHub Pages). O pipeline de dados, os dados brutos e o histórico
de desenvolvimento ficam num repositório privado.

## O que a app mostra

- **8 indicadores climáticos**: precipitação total anual, temperatura média
  anual, amplitude térmica média, ET0 (evapotranspiração de referência,
  método Hargreaves), défice hídrico climático, graus-dia acima de 5°C,
  graus-dia acima de 18°C e dias sem geada
- Climatologias para **Portugal Continental** e por **NUTS II** (Norte, Centro,
  Grande Lisboa, Península de Setúbal, Alentejo, Algarve e Oeste e Vale do
  Tejo)
- Climatologias por célula da grelha de 5 km, ao clicar no mapa
- Três cenários: **histórico** (normal climática 1961–1990), **SSP2-4.5** e
  **SSP5-8.5**
- Três períodos futuros: início (2011–2040), meados (2041–2070) e fim do
  século (2071–2100)
- Mapa de isobandas para cada combinação indicador/cenário/período
- Gráficos por região e por célula

## Metodologia (resumo)

- **Fonte**: [ClimateEU v5](https://sites.ualberta.ca/~ahamann/data/climateeu.html)
  (T. Wang e A. Hamann; Marchi et al., 2020). Downscaling estatístico, com
  grelhas climáticas construídas por rede neuronal. As projeções são a média
  de um ensemble de 8 GCMs CMIP6, em grelha Albers Equal Area de 1 km. Já
  inclui uma correção por lapse-rate de elevação.
- **ET0**: variável `Eref` do ClimateEU (método Hargreaves).
- **Correção local por lapse-rate**: aplicada só à temperatura média
  (`temp_media`), com um DEM de 25 m de Portugal Continental. É uma técnica
  delta/anomalia (Daly et al. 2002, PRISM; Wang et al. 2016, ClimateNA), sem
  resimulação física. Na amplitude térmica a correção cancela-se. Os outros
  indicadores não são temperaturas, por isso não aceitam um delta em °C.
- **Aviso**: o histórico é uma normal climática interpolada
  (observação/reanálise). A fonte exata não está confirmada nos metadados.

## Stack

| Camada | Tecnologia |
|---|---|
| Pipeline de dados (privado) | Python · rasterio/GDAL · numpy · geopandas/shapely · matplotlib/geojsoncontour · pyproj |
| Frontend (este repositório) | JavaScript vanilla · Leaflet · Chart.js |
| Dados | GeoJSON (isobandas), JSON (climatologias, catálogo) |

## Validação

Os indicadores foram comparados com o [xclim](https://github.com/Ouranosinc/xclim)
1.0.1 (Bourgault et al., 2023), em 6000 pontos de 1 km e nos 7 cenários e
períodos.

- A amplitude térmica, calculada pela app, coincide com o xclim
  (r = 1,0000, diferença de 0,01 °C).
- O Hargreaves do xclim dá 8 % mais do que o ET0 do ClimateEU em todos os
  cenários, com o mesmo padrão espacial (r ≥ 0,995).
- O défice hídrico e os graus-dia acima de 5 °C diferem menos de 3,5 %.
- Os graus-dia acima de 18 °C ficam entre os dois cálculos do xclim.
- Os dias sem geada não são verificáveis sem séries diárias.

O painel "Sobre" da app tem o detalhe e a bibliografia.

## Citar e licença

Para citar os dados, ver [`CITATION.cff`](CITATION.cff). Os dados derivados
(pastas `api/` e `data/`) estão sob CC BY 4.0. O código e a metodologia têm
todos os direitos reservados. Ver [`LICENSE.md`](LICENSE.md).

---

Daniel Rodrigues
