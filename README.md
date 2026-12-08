# Gibidumsee metabarcoding pipeline

sedaDNA metabarcoding pipeline for the Gibidumsee sediment cores (trnL P6 and 12S MamP007), built on OBITools4.

## Tools

* OBITools4 Release 4.5.0, native Apple Silicon build, installed in `/usr/local/bin`
* Check the install: `obigrep --version`
* Documentation: https://obitools4.metabarcoding.org
* Snakemake 9.24 in its own conda environment: create it once with `conda env create -f environment.yml`, then `conda activate snakemake` before running the pipeline

## Layout

| Folder | Contents | In git? |
|---|---|---|
| `data/raw` | FASTQ files from sequencing | no |
| `data/reference` | reference databases and the NCBI taxonomy dump | no |
| `config` | sample and tag files for demultiplexing, one per marker | yes |
| `scripts` | pipeline scripts | yes |
| `results` | pipeline outputs | no |
| `tests` | small synthetic files for trying commands | yes |

## Quick test

```bash
obigrep -l 20 tests/tiny.fasta | obiuniq -c sample | obicsv -i -k count -k sample -s
```

Expected result: `read5` is dropped for being too short, `read1` and `read2` collapse into one record with `count` 2, and the remaining reads stay separate because they differ in sample or sequence.

OBITools4 reads annotations written as JSON in the FASTA/FASTQ header, for example `>read1 {"sample":"GIB_001"}`.
