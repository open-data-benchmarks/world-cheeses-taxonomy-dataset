# World Cheeses Taxonomy, Milk Types, Regions & Flavor Profiles Dataset

> Structured catalog of global cheeses with origin countries, milk sources, textures, and flavors — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,187-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,187` total rows, `0.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/world-cheeses-taxonomy-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `cheeses.parquet` | 1,187 | 0.06 MB | [Download Parquet](https://github.com/open-data-benchmarks/world-cheeses-taxonomy-dataset/ |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `cheeses.parquet` | 1,187 | 0.06 MB | cheese, url, milk, country, region |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/world-cheeses-taxonomy-dataset/releases/download/v2026.12/cheeses.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("cheeses.parquet")
```

## Schema Preview (`cheeses.parquet`)

| Column | Parquet Type |
| --- | --- |
| `cheese` | `VARCHAR` |
| `url` | `VARCHAR` |
| `milk` | `VARCHAR` |
| `country` | `VARCHAR` |
| `region` | `VARCHAR` |
| `family` | `VARCHAR` |
| `type` | `VARCHAR` |
| `fat_content` | `VARCHAR` |
| `calcium_content` | `VARCHAR` |
| `texture` | `VARCHAR` |
| `rind` | `VARCHAR` |
| `color` | `VARCHAR` |
| `flavor` | `VARCHAR` |
| `aroma` | `VARCHAR` |
| `vegetarian` | `VARCHAR` |
| `vegan` | `VARCHAR` |
| `synonyms` | `VARCHAR` |
| `alt_spellings` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-cheese-d&utm_source=github&utm_medium=dataset&utm_campaign=world-cheeses-taxonomy-dataset) for structured `ecommerce` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset jainaru/cheese-across-the-world and original public platform records) and enriched with reproducible refresh tooling._
