# scrape-workshop-data

Coördinatenbestanden voor de [scrape-workshop](https://github.com/Sheggle/scrape-workshop)
notebook (stap 9: ziekenhuizen per postcode/straal).

- `nl_pc4_coords.csv` — 4-cijferige postcode (`pc4`) → `lat`, `lon`
- `nl_plaats_coords.csv` — genormaliseerde plaatsnaam (`plaats_norm`) → `lat`, `lon`

De notebook fetcht deze bestanden via `raw.githubusercontent.com`, zodat geocoding
offline werkt zonder externe API (ook in Google Colab).

## Bron

Afgeleid van [GeoNames](https://www.geonames.org/) postcode-dump (`NL.zip`),
gelicentieerd onder [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
