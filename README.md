# Mexico fragrance prices, 15 stores (July–December 2026): sample and aggregates

122,483 rows, one per fragrance product and store: the latest price recorded for each product at 15 stores selling in Mexico, with brand, product line, concentration, size, barcode and quality flags. This dataset is a free trailer of that table: a 450-row sample, counts by brand and by concentration and gender, and the data dictionary.

It is not a snapshot of a single day: each row carries the date of its own latest observation, between July 11 and December 7, 2026.

**Full dataset:** 122,483 rows in 37 columns, one per product and store; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-fragrance-prices-15-stores-sample) or write to contacto@noctivel.com

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 450 rows drawn for this copy from a 500-row selection split equally across the 15 stores (stores with fewer rows enter in full). It is not representative |
| `aggregates/products_by_brand.csv` | Rows and number of stores per brand, counted on the full file: brands with 25 rows or more (spellings that differ only in capitals are grouped), the rest as «Other brands»; no prices |
| `aggregates/products_by_concentration_and_gender.csv` | Rows per concentration and gender, counted on the full file; no prices |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## Coverage of the full file

- 122,483 rows, one per product and store, across 15 stores; prices in Mexican pesos.
- Latest observations between July 11 and December 7, 2026.
- Each row has the store, brand, product line, concentration, gender, size in milliliters, barcode (GTIN-14), price, list price, availability, the dates of the first and latest observation and the number of days observed.

## What Noctivel adds

- One table with the same columns for every store.
- Product line derived from each store's product name; concentration, gender and size in common values.
- Barcodes in GTIN-14 form, kept only when the check digit is valid; for one store that publishes them without it, Noctivel computes the digit (flagged).
- Quality flags for testers, gift sets, sample sizes, 'inspired by' versions, body, home and accessory items, unusual prices and sizes, and old observations; rows are flagged, not removed.
- Its own row identifier; no reviews, ratings, descriptions, images, web addresses, seller names or data about people.

## Provenance

Prices published online by 15 stores in Mexico. Noctivel collected them automatically, without a user account and without the stores' participation, between 2026-07-11 and 2026-12-07, with its own software. For 9 stores the data come from the data interface their web pages use (for 4 of them, also from their product pages); for the other 6, from their websites' pages. The README of the full file gives each store's origin, dates and method. No license or agreement with the stores, which do not endorse the file; not an authenticity or stock guarantee. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices each store published online on each row's date, not completed sales or a market price, and no guarantee of stock or authenticity.
- Latest does not mean same day: 52,019 rows (42.5%) have their latest observation more than 30 days before their store's latest date (flag_stale), and two stores end in September and October.
- It is what each store showed our software in the fragrance sections it read, not its full catalog and not the market. Coverage by store is very uneven, and the same perfume appears once per store: rows from different stores do not add up.
- Incomplete fields: brand on 83.0% of rows, concentration 84.5%, size 75.6%, barcode 37.8%.
- The product line is not normalized across stores: to match products, use the barcode first.
- Testers, gift sets, samples, 'inspired by' versions, body and home products are kept and flagged: filter on the flags before computing typical prices.
- A fixed-date file: it is not updated and there are no later deliveries.
- The sample is split equally across stores: do not use it to estimate shares or prices.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico fragrance prices, 15 stores: sample and aggregates. Version v2026.12.
