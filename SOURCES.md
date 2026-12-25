# Where the size data comes from

All figures are in cm and were last checked on 2026-12-25. When you update a
chart, copy it from the brand's own page and change the date.

| Data | Source |
|---|---|
| Shark helmets | [Shark size guide](https://www.shark-helmets.com/en/pages/size-guide) |
| Caberg helmets | [Caberg size guide](https://www.caberg.it/mondo-caberg/en/2025/02/24/motorcycle-helmet-sizes-how-to-choose-the-right-fit/) |
| HJC helmets | [HJC Europe size chart](https://hjchelmets.eu/pages/size-chart) |
| Arai helmets | [Arai UK size guide](https://whyarai.co.uk/support/size-guide/) |
| Shoei helmets | [Shoei USA fitment guide](https://shoei-helmets.com/shoei-helmet-sizing.html) (the chart is an image) |
| Dainese men's jackets | Size guide on [Racing 5](https://www.dainese.com/us/en/racing-5---men-leather-motorcycle-jacket-2015300110890.html) |
| Dainese women's jackets | Size guide on [Leggenda](https://www.dainese.com/us/en/leggenda---leather-motorcycle-jacket-women-2015300081001.html) |
| Dainese men's pants | [Motorbike trousers, man](https://www.dainese.com/us/en/size-chart-motorbike-trousers-man.html) |
| Dainese women's pants | Size guide on [Delta 4](https://www.dainese.com/us/en/delta-4---womens-motorcycle-leather-pants-2015500006631006.html) |
| Berik jackets and pants | [Berik Australia size chart, April 2025](https://berik.com.au/wp-content/uploads/2025/04/BERIK_SIZE_CHART_APRIL_2025.pdf) |
| AGV helmets | [AGV size guide](https://www.agv.com/us/en/size-guide.html) |
| Airoh helmets | Size charts on [Spark 2](https://www.airoh.com/en/product/spark-2-color/), [Commander 2](https://www.airoh.com/en/product/commander-2-color/) and [H 21](https://www.airoh.com/en/product/h-21-color/) |
| Icon helmets | [Icon helmet size chart](https://www.rideicon.com/helmet-size-chart) |
| Icon jackets | [Icon jacket size chart](https://www.rideicon.com/jacket-size-chart) |
| LS2 helmets | [LS2 user manual](https://ls2helmets.com/user-manual) |
| NEXX helmets | [NEXX 2024 size guide](https://nexx-helmets.com/wp-content/uploads/2023/10/2024_Size_Guide.pdf) |
| Nolan helmets | Size guide on [N80-8](https://nolan-helmets.com/en/products/n80-8-mivedi-pulse-green-black) |
| Schuberth helmets | [S3 data sheet](https://content.schuberth.com/storage/uploads/2025/12/04/251203_Datasheet_S3C_uid_693192c664022.pdf) and [SR1 manual](https://www.manualslib.com/manual/1732890/Schuberth-Sr1.html?page=37) (see the notes) |
| Scorpion helmets | Sizing types A and B on [EXO-R1 Evo II Air](https://scorpionexo.com/eu/product/exo-r1-evo-ii-air-solid/) |
| Suomy helmets | [Suomy size guide](https://app.suomy.com/guida-alle-taglie) |
| Alpinestars jackets and pants | [Alpinestars size guide](https://at.alpinestars.com/en/pages/size-charts) |
| Furygan jackets and pants | [Fury Care Center](https://www.furygan.com/fury-care-center/?lang=en) |
| Held jackets and pants | [Held size chart](https://shop.held.de/en/Service/Size-chart), regular fit, textile |
| Modeka jackets and pants | [Modeka size chart](https://modeka.de/en/size-chart) |
| Oxford men's jackets and pants | [Oxford size guide](https://www.oxfordproducts.com/amfile/file/download/file/1/product/899/) |
| REV'IT! men's jackets | Size guide on [Ignition 4 H2O](https://revitsport.com/en-us/products/en-motorcycle-jacket-ignition-4-h2o-black) |
| REV'IT! women's jackets | Size guide on [Sand 4 H2O Ladies](https://revitsport.com/en-us/products/en-motorcycle-jacket-sand-4-h2o-ladies-black) |
| RST men's jackets | [RST size guides](https://www.rst-moto.com/size-guides) |

## Notes

- These are each brand's general charts. Some models differ, so a result is a
  starting point, not a guarantee of fit. For example, Shark's Race-R Pro stops
  at XL, and its Spartan models list XXL as 63 cm only. Arai also mentions
  XXXS (49-50) and XXXL (65-66) on some models, but its chart leaves them out.
- Ranges are copied as published. Dainese's share their end points (86-90, then
  90-94), and so do some of HJC's, so a measurement on the edge matches two sizes.
- Dainese lists both "chest" and "breast" for women. `ChestCirc` uses "breast",
  assumed to be the fullest point, to match how Berik measures.
- Berik doesn't publish height or arm length, so those fields are left out.
- `ClothGender`: 0 = men, 1 = women.
- Alpinestars' women's chart gives half centimetres. The app matches whole ones, so
  94-98.5 is stored as 94-98 and 98.5-103 as 99-103. `ChestCirc` uses its "bust"
  figures. The page prints the 4XL bust as "113 - 1118"; it is stored as 113-118.
- Schuberth prints one number per size, such as "M (57)". Its 2026 chart puts a 56 cm
  head in M/57 and the SR1 manual lists 56-57 as one size, so each size is stored as
  that number and the one below it.
- REV'IT! publishes inches, converted here to the nearest cm. Its sizes differ between
  models, so each REV'IT! product was checked on its own page. Its pants are sized by
  hip, which the app doesn't ask for, so they are left out.
- Held's leather clothing has a separate chart (46, 48, 50...) that isn't included.
- Icon doesn't publish a waist for jackets. Its sleeve is measured from the back of the
  neck, unlike the other brands' arm length, so it is left out.
- RST doesn't say what the first column of its trousers chart measures, and Oxford lists
  single figures for women instead of ranges, so both are left out.

## Products

`products.json` lists models from each brand's own site, catalogue or size guide, on
2026-12-25. It is a selection, not every model: some sites show only part of their range.
There are none yet for Modeka.

- `Url` is the brand's page for the model, or for its range where no page was found.
- `Category` is left out where the source doesn't state it.
- `Sizes` is there only for a model whose chart or size range differs from the brand's
  general one. All other models use the general chart, which was not checked for each.
  In particular, some Alpinestars and Dainese textile clothing may be sold as S, M, L
  rather than in the numbers the general chart uses.
- `Genders`: 0 = men, 1 = women. Clothing not named as women's is listed as men's.
