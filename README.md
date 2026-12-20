# NAS drive dataset

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21225049-blue)](https://doi.org/10.5281/zenodo.21225049)

**Cite:** NASdisks (2026), *NAS Drive Dataset*, Zenodo. doi:[10.5281/zenodo.21225049](https://doi.org/10.5281/zenodo.21225049)

An original dataset of 379 NAS and enterprise drives (hard drives and SSDs). It contains full specs, a **CMR vs SMR classification**, and **annualized failure rates** that we calculate from Backblaze Drive Stats.

The CMR/SMR classification and the drive specs are the core of this dataset. They are our own original research. We collected them from manufacturer datasheets, and we decoded the model numbers. Manufacturers do not publish one shared CMR/SMR list. We built one. The failure-rate column adds rates that we calculate from the raw Backblaze Drive Stats data. The calculation is ours, and the underlying counts are from Backblaze.

We maintain the dataset at [nasdisks.com](https://www.nasdisks.com/). The site uses the same data to compare NAS drives across seven Amazon regions.

> **These files are a dated snapshot and may be out of date.** The current dataset is always up to date at **[nasdisks.com/data/](https://www.nasdisks.com/data/)**. Download the latest version there, or call the CORS-enabled endpoints below. The filename of each file in `data/` contains its export date. Thus you always know the age of your copy.

## What's inside

**Price trends:** The [`price-trends/`](price-trends/) folder contains two charts of the NAS drive market over time, and the calculated data for each chart:

- The monthly median \$/TB for consumer and enterprise drives (the storage price crunch).
- How often each drive is on sale, and the size of the discount.

| File | Rows | What it is |
|------|------|------------|
| [`data/drives-2026-12-20.csv`](data/drives-2026-12-20.csv) | 379 | The main file. It has one flat row for each drive, with all specs and the failure rate. |
| [`data/drives-2026-12-20.json`](data/drives-2026-12-20.json) | 379 | The same rows as JSON (a mirror of the live API). |
| [`data/cmr-reference-2026-12-20.csv`](data/cmr-reference-2026-12-20.csv) | 379 | The source of truth for specs and the CMR/SMR classification, including idle/seek noise and helium fill. Each row has a `confidence` flag. Our original research. |
| [`data/backblaze-afr-2026-12-20.csv`](data/backblaze-afr-2026-12-20.csv) | 27 | Lifetime annualized failure rates to the end of Q3 2026, from the lifetime table that Backblaze publishes with its Drive Stats report. |
| [`data/series-reliability-2026-12-20.csv`](data/series-reliability-2026-12-20.csv) | - | Manufacturer specs for each series (warranty, rated workload, MTBF). We use them as context where Backblaze has no data. |

## Quick start

You can use the files in `data/` as they are. You can also get the data from a live endpoint. The endpoints are CORS-enabled and cached. They need no key and have no rate limit.

```bash
# JSON: { source, license, attribution, count, drives: [...] }
curl -s https://www.nasdisks.com/data/drives.json | jq '.drives[0]'

# Flat CSV
curl -s https://www.nasdisks.com/data/drives.csv
```

## Columns (`drives-2026-12-20.csv` / `drives-2026-12-20.json`)

| Column | Meaning |
|--------|---------|
| `model` | The manufacturer model number, for example `WD80EFPX`. |
| `brand` | The brand, for example WD, Seagate, Toshiba, or Samsung. |
| `line` | The product line, for example Red Plus, IronWolf Pro, N300, Exos, or Ultrastar. |
| `capacity_tb` | The capacity in TB. |
| `rpm` | The rotational speed. |
| `cache_mb` | The DRAM cache in MB. |
| `interface` | SATA, SAS, or NVMe. |
| `form_factor` | 3.5, 2.5, M.2, U.2, or U.3. |
| `recording_tech` | `cmr` or `smr`. Empty for SSDs. This is the most important field for RAID/NAS use. |
| `acoustic_idle_db` / `acoustic_seek_db` | The idle and seek noise as A-weighted sound power (dB), from manufacturer datasheets. Null if the manufacturer does not publish it. |
| `is_helium` | Whether the drive is helium-sealed: `true`/`false` in JSON, `1`/`0` in the CSV. Null if this is not known for certain. |
| `drive_class` | NAS, NAS-Pro, Enterprise, Surveillance, or Desktop. |
| `in_production` | Whether the drive is currently sold new. |
| `also_sold_as` | Equivalent SKUs that we merged into this drive. They are format, firmware, secure-erase, or OEM variants of the same physical drive. In the CSV, a `;` separates the values. In JSON, the field is an array. Empty if there are none. |
| `afr_pct` | The lifetime annualized failure rate to the end of Q3 2026, from Backblaze Drive Stats. Null if Backblaze does not track the model. |
| `reliability_drive_count` / `reliability_drive_days` / `reliability_failures` | The raw Backblaze figures behind `afr_pct`. |
| `reliability_source` | The source of the failure rate. |

## Methodology

- **CMR vs SMR** is our original classification. We built it from manufacturer datasheets and by decoding model numbers. Manufacturers put SMR drives into NAS lines and do not label them as SMR. This dataset exists because there was no single authoritative reference for each model. The `confidence` column in `cmr-reference-2026-12-20.csv` shows the certainty for each row.
- **Noise and helium** data come from manufacturer datasheets (idle/seek A-weighted sound power, and the helium-seal designation). The compilation is ours. We license it under CC BY 4.0, together with the other specs.
- **Failure rates** come from the lifetime table in the Backblaze Drive Stats report for Q3 2026. A lifetime rate uses all drive-days and failures of a model since Backblaze installed it, so the sample for each model is large. We check each row: failures / (drive-days / 365) gives the published rate. Where we list one model under several part numbers, we add the drive-days and failures together and calculate the rate again. The fleet rate is ~1.41%. If Backblaze does not track a model, we leave its rate null and do not guess.
- The failure-rate calculation and method are ours. The underlying counts are from Backblaze (see the licence section).
- **`series-reliability-2026-12-20.csv`** gives manufacturer-rated context (warranty, workload TB/year, MTBF) for the lines that Backblaze does not run.

## Licence & attribution

**Short version: the specs and CMR/SMR data are fully open (CC BY 4.0). The failure-rate fields are free to use but must credit Backblaze and cannot be resold on their own.**

### 1. Drive specs, CMR/SMR classification, and acoustics - CC BY 4.0

Our original work (every field *except* the failure-rate ones). Licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); full text in [`LICENSE`](LICENSE).

- **You can:** copy, modify, redistribute and build on it - including commercially.
- **You must:** credit the source, e.g.
  ```
  Drive specs & CMR/SMR by nasdisks.com, CC BY 4.0
  ```
  A link back to https://www.nasdisks.com/ is enough.

### 2. Failure-rate data - Backblaze's terms (NOT CC BY 4.0)

The fields `afr_pct`, `reliability_drive_count`, `reliability_drive_days`, `reliability_failures` (in `drives-2026-12-20.csv` / `drives-2026-12-20.json`) and all of `backblaze-afr-2026-12-20.csv` are derived from Backblaze Drive Stats. The computation is ours; the underlying counts are Backblaze's.

- **You can:** use it for free, and build (and even sell) derivative works from it.
- **You must:** credit Backblaze as the source.
- **You can't:** sell the raw data itself.
- Backblaze does not endorse this project. Details in [`NOTICE`](NOTICE).

## Updates

This repo is a snapshot from one point in time. The date in each filename is its export date. For current data, use [nasdisks.com/data/](https://www.nasdisks.com/data/) or the endpoints above.

## Changelog

- **2026-12-20 - v1.0.7** - 379 drives (273 HDD + 106 SSD), up from 298. Added 81 CMR hard drives that are sold new on Amazon US or DE: new revisions of WD Red Plus, Red Pro, Purple, Purple Pro and Gold, Seagate IronWolf Pro and SkyHawk AI up to 32TB, Exos 7E10, Exos X24 SAS and Exos M, Toshiba MG09, MG10, MG11 and N300 (MN11), and Synology HAT. Corrected cache, helium and noise values for several WD rows from current datasheets. Seagate "Z" retail part numbers now appear in `also_sold_as`. Failure rates are unchanged (Backblaze lifetime table to the end of Q3 2026, 21 drives with a rate).
- **2026-12-16 - v1.0.5** - Failure rates now come from the Backblaze lifetime table to the end of Q3 2026 (~1.41% fleet), not from a rolling window. 298 drives (192 HDD + 106 SSD), 21 with a failure rate. Fewer drives have a rate because Backblaze leaves models with few drives out of its lifetime table.
- **2026-09-04 - v1.0.4** - Refreshed the Backblaze failure rates. They now cover a rolling window to the end of Q2 2026 (all of 2025, plus Q1 and Q2 2026, ~1.41% fleet). We calculated them from the raw Backblaze Q2 2026 Drive Stats. 273 drives (167 HDD + 106 SSD), 25 with a failure rate. Added recent PCIe 5.0 and NAS-cache SSDs (Crucial P510, Corsair MP700 Elite, Synology SNV3410/SNV3510). Sub-TB drive capacities are now correct (they were 0). The dataset no longer includes NAS enclosures.
- **2026-07-16 - v1.0.3** - Refreshed the Backblaze failure rates to a rolling window to the end of Q1 2026 (all of 2025, plus Q1 2026, ~1.34% fleet). 208 drives, 25 with a failure rate.
- **2026-06-26 - v1.0.2** - Refreshed to the current live catalog (149 drives). Minor catalog reconciliation since v1.0.1.
- **2026-06-21 - v1.0.1** - Added per-drive noise (idle/seek A-weighted sound power, dB) and helium fields. Corrected WD40EZAX / WD60EZAX to CMR. The newer EZAX is CMR. Only the older EZAZ is SMR.
- **2026-06-16 - v1.0.0** - Initial public dataset: full specs, CMR/SMR classification, full-year 2025 Backblaze annualized failure rates.
