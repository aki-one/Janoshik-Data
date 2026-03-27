# Grey Market Peptide Lab Testing Dataset

8,724 unique Certificates of Analysis (COAs) from independent labs, collected from 390+ research peptide vendor websites. Covers 393 compounds across 119 testing labs.

## Data

| File | Description |
|------|-------------|
| `ocr_normalized.csv` | **Main dataset.** Deduplicated COAs with canonical compound names, dosage, purity, vendor domains, and all extracted fields. |
| `ocr_deduped.csv` | Deduplicated COAs before compound normalization. |
| `ocr_results_raw.csv` | 19,624 raw OCR results before deduplication. |
| `compound_mapping.csv` | Mapping of 4,149 raw sample names to 393 canonical compound names. |
| `COA_images/` | All 8,724 COA images (resized to 800px wide). |

## Fields

`ocr_normalized.csv` columns:

- `verification_key` — unique lab-issued verification code per COA
- `task_number` — lab job/task number
- `lab` — testing laboratory name
- `sample` — sample name as written on the COA
- `compound_canonical` — normalized compound name (e.g. Tirzepatide, BPC-157)
- `dosage` — extracted dosage (e.g. 10mg, 5mg/ml)
- `manufacturer` — manufacturer name
- `batch` — batch/lot number
- `client` — who submitted the sample for testing
- `testing_ordered` / `sample_received` / `analysis_concluded` — dates
- `results` — compound test results (amounts, purity %)
- `found_on_domains` — vendor websites where this COA was found
- `domain_count` — number of unique vendor sites hosting this COA
- `image_count` — number of duplicate images found

## Coverage

- **Date range:** 2020–2026
- **Top compounds:** Retatrutide (602), Tirzepatide (583), BPC-157 (330), Semaglutide (277), GHK-Cu (234)
- **Top labs:** Janoshik (~6,900), Chromate (710), Freedom Diagnostics (~370), Analiza Białek (194)
- **Vendor sites:** 390+
