# Licença

Copyright (c) 2026 Daniel Rodrigues

Este repositório tem duas partes com licenças diferentes.

## Dados derivados: CC BY 4.0

Os resultados calculados neste projeto estão disponíveis nos termos da licença
[Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt).
São as climatologias dos 8 indicadores por NUTS II, por bloco de 5 km e para
Portugal Continental, e os mapas em isobandas. Estão nas pastas `api/`,
`data/series/` e `data/raster/`, e no ficheiro `data/cells_grid.geojson`.

Pode copiar, redistribuir e adaptar estes dados, incluindo para fins
comerciais. Tem de citar a origem como indica o ficheiro `CITATION.cff` e
dizer se fez alterações.

## Código e metodologia: todos os direitos reservados

O código do frontend (`index.html`, `js/`, `CSS/`) e a metodologia descrita
no README não são de código aberto. Não podem ser copiados, modificados nem
redistribuídos sem autorização escrita do autor. Ver o código para estudo
pessoal não precisa de autorização.

O pipeline de cálculo não está neste repositório.

## Dados de terceiros

Os dados de origem mantêm os termos das respetivas fontes. Não são
redistribuídos aqui.

- Clima histórico e projeções: ClimateEU v5, de T. Wang e A. Hamann. A página
  da fonte não indica uma licença. Citação recomendada pelos autores: Marchi
  et al. (2020), Scientific Data 7, 428, DOI 10.1038/s41597-020-00763-0, e
  Mahony et al. (2022), International Journal of Climatology 42, 5871–5891.
- Os limites das regiões NUTS II (`data/nuts2_display.geojson`) vêm da Carta
  Administrativa Oficial de Portugal (CAOP), da Direção-Geral do Território.
  Não estão incluídos na licença CC BY deste projeto.
- Elevação: ASTER GDEM, da NASA e do METI. Usada só no cálculo e não
  redistribuída.

## Contacto

Daniel Rodrigues, drodrigues704@gmail.com
