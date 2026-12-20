# Changelog

All notable changes to this dataset are recorded here. Each release corresponds to a dated snapshot in `data/`.

- 2026-12-20 - v1.0.7 - 379 drives (273 HDD + 106 SSD), up from 298. Added 81 CMR hard drives that are sold new on Amazon US or DE: new revisions of WD Red Plus, Red Pro, Purple, Purple Pro and Gold, Seagate IronWolf Pro and SkyHawk AI up to 32TB, Exos 7E10, Exos X24 SAS and Exos M, Toshiba MG09, MG10, MG11 and N300 (MN11), and Synology HAT. Corrected cache, helium and noise values for several WD rows from current datasheets. Seagate "Z" retail part numbers now appear in `also_sold_as`. Failure rates are unchanged (Backblaze lifetime table to the end of Q3 2026, 21 drives with a rate).
- 2026-12-16 - v1.0.5 - Failure rates now come from the Backblaze lifetime table to the end of Q3 2026 (~1.41% fleet), not from a rolling window. 298 drives (192 HDD + 106 SSD), 21 with a failure rate. Fewer drives have a rate because Backblaze leaves models with few drives out of its lifetime table.
- 2026-09-04 - v1.0.4 - Refreshed Backblaze failure rates to a rolling window through Q2 2026 (full-year 2025 plus the Q1 and Q2 2026 quarters, ~1.41% fleet), computed from Backblaze's raw Q2 2026 Drive Stats; 273 drives (167 HDD + 106 SSD), 25 with a failure rate. Added recent PCIe 5.0 and NAS-cache SSDs (Crucial P510, Corsair MP700 Elite, Synology SNV3410/SNV3510); sub-TB capacities now reported correctly (were 0); NAS enclosures no longer included.
- 2026-07-16 - v1.0.3 - Refreshed Backblaze failure rates to a rolling window through Q1 2026 (full-year 2025 plus the Q1 2026 quarter, ~1.34% fleet); 208 drives, 25 with a failure rate.
- 2026-06-26 - v1.0.2 - Refreshed to the current live catalog (149 drives); minor catalog reconciliation since v1.0.1.
- 2026-06-21 - v1.0.1 - Added per-drive noise (idle/seek A-weighted sound power, dB) and helium fields. Corrected WD40EZAX / WD60EZAX to CMR (newer EZAX is CMR; only older EZAZ is SMR).
- 2026-06-16 - v1.0.0 - Initial public dataset: full specs, CMR/SMR classification, full-year 2025 Backblaze annualized failure rates.
