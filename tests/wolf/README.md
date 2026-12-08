# Wolf test dataset

A small, known dataset for checking that the pipeline runs from start to finish before real sedaDNA runs exist. The reads come from the OBITools4 wolf diet tutorial (four wolf scats, 12S V5 primers), so this tests the pipeline's mechanics and the metadata join, not the sedaDNA markers.

## Files

| File | Where | In git? |
|---|---|---|
| `wolf_F.fastq`, `wolf_R.fastq` | `data/raw/wolf/` | no |
| `db_v05_r117.fasta.gz` (reference database, 11,200 sequences with taxids) | `data/reference/wolf/` | no |
| NCBI taxonomy for `obitag` (`ncbitaxo_20261127.tgz`, downloaded from NCBI on 27 Nov 2026) | `data/reference/taxonomy/` | no |
| `tagmap_wolf.csv` (stands in for the lab's plate map) | here | yes |
| `metadata_wolf.csv` (cleaned metadata, same columns as the lab sheet) | here | yes |

The raw files come from the tutorial archive, kept in `data/raw/wolf/wolf_diet_dataset.tgz`. Both FASTQ files hold 45,276 reads.

## How the two CSVs fit together

* `tagmap_wolf.csv` is a valid `obimultiplex -s` file. The first five columns are the ones OBITools4 requires. `ext_id` and `pcr_rep` are extra columns, which `obimultiplex` adds to each read as annotations.
* `metadata_wolf.csv` has one row per extraction. It joins to the tag map on `ext_id`.
* `id_code` groups extractions of the same sample. Here it is the `ext_id` without its `_E` suffix, but in the real sheet it has to be assigned by hand, because some repeat extractions were logged under different numbers.

## Test roles

The four wolf PCRs are four different scats. The roles below are assigned purely to exercise each part of the pipeline.

| ext_id | PCRs | Expected after demultiplexing | What it tests |
|---|---|---|---|
| WLF_Seda_001_E1 | 13a_F730603, 15a_F730814 | reads in both | PCR replicates stay separate through to the final table |
| WLF_Seda_002_E1 | 26a_F040644 | reads | collapse on `id_code` (shares WLF_Seda_002 with E2) |
| WLF_Seda_002_E2 | 29a_F260619 | reads | collapse on `id_code` |
| WLF_Seda_003_E1 | none | dropped before demultiplexing | `smethod` filter (it is a WGS row) |
| EBC_T01_E1 | EBC_T01_PCR1 | 0 reads | empty samples and the extraction blank flag |
| NTC_T01 | NTC_T01_PCR1 | 0 reads | empty samples and the PCR negative flag |

The two control tags (`ctgcgct`, `tcgtgtg`) were checked against the reads and appear in none of them.

## Cleaning conventions used here

These match the fixes needed for the real metadata sheet:

* UTF-8, comma separated, decimal points
* lower case for categorical values (`seda`, `blank`, `barcode`, `wgs`)
* ISO dates (`2026-11-27`)
* column names in snake_case (`Qubit_ng/ul` becomes `qubit_ng_ul`, `Coring_year` becomes `coring_year`); the row number column `#` is dropped, because `obimultiplex` reads lines starting with `#` as comments
* Qubit readings out of range go in `qubit_flag` (`lo`, `hi`), leaving `qubit_ng_ul` numeric
* new `sample_type` column: `sample`, `extraction_blank` or `pcr_negative`
* `seq_id` uses the letter T so test IDs never collide with the real A series

`sp` is set to `seda` for the wolf rows so they pass the same filter as real samples.
