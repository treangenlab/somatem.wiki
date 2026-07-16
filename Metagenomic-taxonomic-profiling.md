# Metagenomic Taxonomic Profiling

The `taxonomic_profiling` workflow profiles long-read shotgun metagenomes after Somatem read preprocessing. It supports Sylph, LEMUR with MAGnet, Kraken2, and SingleM.

Sylph is the default profiler.

## Workflow overview

All profiler routes begin with:

1. Raw NanoPlot quality assessment
2. Optional Deacon host depletion for supported human- or mouse-associated samples
3. Chopper read filtering
4. Final NanoPlot quality assessment

Somatem then runs the selected taxonomic profiler and builds a portable HTML summary report.

## Choosing a profiler

| Profiler | Select with | Main use |
|---|---|---|
| Sylph | `--taxonomic_profiler sylph` | Fast genome-sketch-based profiling; default route |
| LEMUR + MAGnet | `--taxonomic_profiler lemur-magnet` | LEMUR classification followed by MAGnet analysis |
| Kraken2 | `--taxonomic_profiler kraken2` | Exact k-mer taxonomic classification with a Kraken2 database |
| SingleM | `--taxonomic_profiler singlem` | Marker-gene-based microbial community profiling |

The best choice depends on the biological question, available database, expected organisms, desired sensitivity, and computational resources. Results from different profilers are not directly interchangeable because the underlying reference collections and algorithms differ.

## Input sample sheet

```csv
sample,fastq_1
sample_01,/absolute/path/sample_01.fastq.gz
sample_02,/absolute/path/sample_02.fastq.gz
```

## Basic usage

Run the default Sylph prokaryotic profile:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/taxonomy \
    --threads 24
```

Equivalent short alias:

```bash
somatem tax \
    --input samples.csv \
    --outdir results/taxonomy
```

## Sylph

### Standard database groups

| Group | Command-line value |
|---|---|
| Prokaryotic | `prokaryotic` |
| Viral | `viral` |
| Fungal | `fungal` |
| Combined custom/unified collection | `all` |

Prokaryotic example:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/sylph_prokaryotic \
    --taxonomic_profiler sylph \
    --sylph_taxonomic_group prokaryotic
```

Viral example:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/sylph_viral \
    --taxonomic_profiler sylph \
    --sylph_taxonomic_group viral
```

Custom Sylph database:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/sylph_custom \
    --taxonomic_profiler sylph \
    --sylph_db /absolute/path/custom.syldb
```

A custom `--sylph_db` overrides `--sylph_taxonomic_group`.

Somatem converts the Sylph profile into an interactive TaxBurst visualization.

## LEMUR and MAGnet

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/lemur_magnet \
    --taxonomic_profiler lemur-magnet \
    --rank species
```

Important parameters:

| Parameter | Default | Description |
|---|---|---|
| `--lemur_db` | Under `SOMATEM_DB_DIR` | LEMUR database directory |
| `--lemur_taxonomy` | `taxonomy.tsv` in the LEMUR database | Taxonomy mapping |
| `--rank` | `species` | Reporting rank |

This route runs LEMUR first and passes its classification report into MAGnet. The final result set can therefore contain outputs from both stages.

## Kraken2

Use the automatically managed Standard-8 database:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/kraken2 \
    --taxonomic_profiler kraken2
```

Use a custom database:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/kraken2_custom \
    --taxonomic_profiler kraken2 \
    --kraken2_db /absolute/path/kraken2_db
```

Relevant options:

| Parameter | Default | Description |
|---|---:|---|
| `--kraken2_db` | Unset | Optional custom Kraken2 database |
| `--kraken2_save_reads_assignment` | `true` | Save per-read assignments |
| `--kraken2_save_output_fastqs` | `false` | Save classified and unclassified FASTQ outputs |

Saving classified FASTQ files can substantially increase disk use.

## SingleM

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/singlem \
    --taxonomic_profiler singlem
```

SingleM produces a taxonomic profile, an OTU table, and an interactive Krona-style profile.

## Host depletion

For non-16S data, Somatem enables Deacon when `sample_environment` contains `human` or `mouse`.

Human gut example:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/human_gut \
    --sample_environment human_gut
```

Soil example:

```bash
somatem taxonomic_profiling \
    --input samples.csv \
    --outdir results/soil \
    --sample_environment soil
```

Review the host-depletion report before interpreting low-abundance microbial calls.

## Outputs

Profiler-dependent outputs include:

- Raw and filtered read-quality reports
- Filtered FASTQ files
- Host-depletion statistics when Deacon runs
- Sylph profile tables and TaxBurst HTML
- LEMUR classification and MAGnet reports
- Kraken2 reports and optional read assignments or FASTQ files
- SingleM taxonomic profile, OTU table, and interactive visualization
- Portable metagenomic taxonomic-profiling summary report
- Nextflow and software provenance in `pipeline_info/`

## Parameter-file examples

### Sylph

```yaml
input: /absolute/path/samples.csv
outdir: /absolute/path/results/sylph
threads: 24
data_type: metagenomic
taxonomic_profiler: sylph
sylph_taxonomic_group: prokaryotic
sample_environment: human_gut
minq: 10
minlen: 500
```

### Kraken2

```yaml
input: /absolute/path/samples.csv
outdir: /absolute/path/results/kraken2
threads: 24
data_type: metagenomic
taxonomic_profiler: kraken2
kraken2_db: /absolute/path/kraken2_db
kraken2_save_reads_assignment: true
kraken2_save_output_fastqs: false
```

Run either file with:

```bash
somatem taxonomic_profiling --params_file taxonomy.yml
```

## Interpreting results

For every profiler:

- Review positive and negative controls.
- Check how many reads remained after preprocessing and host depletion.
- Confirm that the chosen database contains the expected organism group.
- Treat low-abundance detections cautiously.
- Distinguish read classification from evidence of organism viability.
- Record the profiler and database version because they can materially change the result.

For sensitive applications, compare more than one method and investigate important calls at the read or alignment level.

## Troubleshooting

### The wrong organisms are being searched

Check `--sylph_taxonomic_group`, `--sylph_db`, or the selected Kraken2/LEMUR/SingleM database. A prokaryotic-only database will not provide a complete viral or fungal profile.

### A database is repeatedly downloaded

Set a persistent database location:

```bash
export SOMATEM_DB_DIR=/shared/databases/somatem
```

### Host reads dominate the result

Confirm that `sample_environment` activates the correct Deacon index. If the sample is human- or mouse-associated, inspect the depletion statistics and consider explicitly supplying the appropriate index.

### Different profilers disagree

This is expected in some samples. Compare reference-database coverage, classification thresholds, the reads supporting each call, and whether the method is whole-genome-, k-mer-, or marker-based.

## Source

- [Taxonomic-profiling subworkflow](https://github.com/treangenlab/somatem/blob/main/subworkflows/local/taxonomic-profiling.nf)
- [Example metagenomic sample sheet](https://github.com/treangenlab/somatem/blob/main/assets/samplesheets/meta_tax_samples.csv)
- [Somatem citations](https://github.com/treangenlab/somatem/blob/main/CITATIONS.md)