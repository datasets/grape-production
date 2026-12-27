China grows more grapes than Italy and France put together. In 1980 it grew almost none. This dataset shows how many grapes each country grew, for wine, eating and raisins, and on how much land, by year since 1961.

## What stands out

- **China passed Italy in 2010** and has led the world every year since. It grew 17 million tonnes in 2024.
- **France's 2024 harvest was its smallest since at least 1961:** 4.7 million tonnes, down from 12.5 million in 1973.
- **France, Italy and Spain have pulled up half their vines since 1961.** That is 2.5 million hectares, an area bigger than Wales.
- **China eats its grapes rather than drinking them.** About [five in six are table grapes](https://www.oiv.int/sites/default/files/documents/OIV_Statistical_Brief-Wine_Table_Grapes_and_Dried_Grapes_in_2024.pdf).
- **Spain has the most vineyard land in the world,** yet China grows three times as many grapes.
- **India went from 70,000 tonnes in 1961 to 3.9 million.**

## Data

- `data/countries.csv`: one row per country and year, with the harvest in tonnes, the land in hectares, the yield and the share of the world's harvest.
- `data/world.csv`: the same for the whole world.

## Caveats

- **These are all grapes, not just wine grapes.**
- **Not every figure is official.** China's 2024 figure is FAO's estimate, but its 2023 one is official and tells the same story. In all, 37 of the 92 countries' 2024 figures are not official. The status columns say which.
- **The file runs to 2024.** FAO publishes each year's figures about a year later.

## Source and licence

FAO. 2025. [FAOSTAT: Crops and livestock products](https://www.fao.org/faostat/en/#data/QCL). Accessed on 27 December 2026. Licence: CC-BY-4.0. FAO's [database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/en/) add that the data must not be used to suggest FAO's endorsement or to promote a company or its products. We kept the grape rows, put the figures side by side and worked out each country's share of the world's harvest; FAO does not endorse this copy.

See also [Burgundy grape harvest dates since 1370](https://datahub.io/core/burgundy-harvest-dates), [apple production by country](https://datahub.io/core/apple-production) and [orange production by country](https://datahub.io/core/orange-production).

## Upkeep

Updated annually: a job looks for FAO's new file five times a year and checks that the countries add up to FAO's total. Figures quoted here and in the chart text are for 2024 unless they say otherwise.
