# E-Commerce Jewelry Store Order & SKU Purchase History Dataset

> Item-level jewelry e-commerce transactions with brands, materials, gemstones, prices, and timestamps — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-95,911-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`95,911` total rows, `1.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/ecommerce-jewelry-purchase-history-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `jewelry.parquet` | 95,911 | 1.91 MB | [Download Parquet](https://github.com/everyinfra/ecommerce-jewelry-purchase-history-datase |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `jewelry.parquet` | 95,911 | 1.91 MB | 2018-12-01 11:40:29 UTC, 1924719191579951782, 1842195256808833386, 1, 1806829201890738522 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/ecommerce-jewelry-purchase-history-dataset/releases/download/v2026.12/jewelry.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("jewelry.parquet")
```

## Schema Preview (`jewelry.parquet`)

| Column | Parquet Type |
| --- | --- |
| `2018-12-01 11:40:29 UTC` | `VARCHAR` |
| `1924719191579951782` | `VARCHAR` |
| `1842195256808833386` | `VARCHAR` |
| `1` | `VARCHAR` |
| `1806829201890738522` | `VARCHAR` |
| `jewelry.earring` | `VARCHAR` |
| `0` | `VARCHAR` |
| `561.51` | `VARCHAR` |
| `1515915625207851155` | `VARCHAR` |
| `column09` | `VARCHAR` |
| `red` | `VARCHAR` |
| `gold` | `VARCHAR` |
| `diamond` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Monitor live jewelry & luxury SKU pricing across Etsy, Amazon, eBay, and 156 platforms (1,595 APIs).

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-ecjewel-a&utm_source=github&utm_medium=dataset&utm_campaign=ecommerce-jewelry-purchase-history-dataset
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset mkechinov/ecommerce-purchase-history-from-jewelry-store and original public platform records) and enriched with reproducible refresh tooling._
