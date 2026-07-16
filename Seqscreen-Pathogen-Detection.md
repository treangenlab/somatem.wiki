# SeqScreen Pathogen Detection

The `seqscreen` workflow runs Somatem's modular Nextflow port of SeqScreen on nucleotide FASTA input. It combines taxonomic assignment, functional assignment, biological-threat reference screening, optional HMM analysis, and portable TSV and HTML reporting.

SeqScreen accepts assembled or otherwise prepared FASTA sequences. It does not run Somatem's shared NanoPlot, Deacon, or Chopper preprocessing route.

## Important interpretation note

SeqScreen is a sequence-screening and annotation workflow. A flagged sequence is not, by itself, proof that a regulated pathogen, viable organism, or intentional threat is present. Important findings should be reviewed using the supporting alignments, sequence context, controls, database provenance, and an appropriate confirmatory workflow.

## Input sample sheet

Use a two-column CSV:

```csv
sample,fasta
sample_01,/absolute/path/sample_01.fasta
sample_02,/absolute/path/sample_02.fna.gz
```

Requirements:

- One FASTA file per sample
- Unique sample names without spaces
- FASTA extensions such as `.fa`, `.fasta`, `.fna`, or gzip-compressed equivalents
- Existing, readable file paths

## Database requirement

SeqScreen uses a separately installed SeqScreen database and does not use Somatem's automatic database-download subworkflow.

Supply the database directory explicitly:

```bash
--seqscreen_db /absolute/path/SeqScreenDB_23.4
```

## Basic usage

```bash
somatem seqscreen \
    --input seqscreen_samples.csv \
    --outdir results/seqscreen \
    --threads 24 \
    --seqscreen_db /absolute/path/SeqScreenDB_23.4
```

When `--outdir` is omitted, the SeqScreen command defaults to:

```text
seqscreen_results
```

## Fast and sensitive modes

Somatem supports two SeqScreen modes.

### Fast mode

```bash
somatem seqscreen \
    --input seqscreen_samples.csv \
    --outdir results/seqscreen_fast \
    --seqscreen_db /absolute/path/SeqScreenDB_23.4 \
    --seqscreen_mode fast
```

Fast mode uses:

- BSAT and VFDB Bowtie2 screening
- BSAT and VFDB RAPSearch2 screening
- Biological-threat blacklist processing
- DIAMOND BLASTX
- Centrifuge
- Fast taxonomic assignment
- Functional assignment
- TSV and HTML report generation
- Reference inference

### Sensitive mode

```bash
somatem seqscreen \
    --input seqscreen_samples.csv \
    --outdir results/seqscreen_sensitive \
    --seqscreen_db /absolute/path/SeqScreenDB_23.4 \
    --seqscreen_mode sensitive
```

Sensitive mode adds or substitutes more alignment-intensive steps, including:

- BLASTN against nucleotide references
- BLASTN against MEGARes
- MUMmer
- BLASTX
- Outlier detection
- Sensitive taxonomic assignment

Sensitive mode generally requires more runtime, storage, and compute.

## Optional sequence windowing

Window long sequences before screening:

```bash
somatem seqscreen \
    --input seqscreen_samples.csv \
    --outdir results/seqscreen_windows \
    --seqscreen_db /absolute/path/SeqScreenDB_23.4 \
    --seqscreen_window true \
    --seqscreen_window_length 200 \
    --seqscreen_window_overlap 100
```

Parameters:

| Parameter | Default | Description |
|---|---:|---|
| `--seqscreen_window` | `false` | Enable sliding-window FASTA generation |
| `--seqscreen_window_length` | `200` | Window length |
| `--seqscreen_window_overlap` | `100` | Overlap between windows |

Windowing can increase sensitivity to localized sequence features, but it also increases the number of records and can complicate interpretation. Keep the parent-sequence context available.

## Optional HMM screening

Enable HMMscan:

```bash
somatem seqscreen \
    --input seqscreen_samples.csv \
    --outdir results/seqscreen_hmm \
    --seqscreen_db /absolute/path/SeqScreenDB_23.4 \
    --seqscreen_hmmscan true
```

## Key parameters

| Parameter | Default | Description |
|---|---:|---|
| `--seqscreen_mode` | `fast` | `fast` or `sensitive` |
| `--seqscreen_evalue` | Unset | Optional E-value cutoff |
| `--seqscreen_taxlimit` | `25` | Taxonomic-result limit |
| `--seqscreen_hmmscan` | `false` | Enable HMMscan |
| `--seqscreen_ancestral` | `false` | Include ancestral-taxonomy behavior |
| `--seqscreen_includecc` | `false` | Include cellular-component terms where supported |
| `--seqscreen_bitscore` | `5` | Bit-score threshold |
| `--seqscreen_report_prefix` | `false` | Prefix report entries where supported |
| `--seqscreen_online` | `false` | Enable online behavior where supported |
| `--seqscreen_format` | `1` | Report-format selection |
| `--seqscreen_taxonomy_confidence_threshold` | `0` | Taxonomy confidence threshold |
| `--seqscreen_filter_taxon` | Empty | Taxon to filter |
| `--seqscreen_keep_taxon` | Empty | Taxon to retain |

Use non-default thresholds only when their effect on sensitivity and specificity is understood and documented.

## Outputs

The formatted output directory contains the principal user-facing results:

- Final SeqScreen TSV report
- Portable HTML report
- Taxonomic-assignment results
- Functional-assignment results
- Reference-inference output
- Mode-specific intermediate reports
- Software versions

Depending on mode and enabled options, intermediate results can include:

- Bowtie2 SAM files
- RAPSearch2 tables
- Threat-list results
- DIAMOND or BLASTX outputs
- Centrifuge results
- BLASTN outputs
- MEGARes hits
- MUMmer outputs
- HMMscan outputs
- Outlier-detection tables

## Parameter-file examples

### Fast mode

```yaml
input: /absolute/path/seqscreen_samples.csv
outdir: /absolute/path/results/seqscreen_fast
threads: 24
seqscreen_db: /absolute/path/SeqScreenDB_23.4
seqscreen_mode: fast
seqscreen_window: false
seqscreen_hmmscan: false
seqscreen_taxlimit: 25
seqscreen_bitscore: 5
```

### Sensitive mode with windows

```yaml
input: /absolute/path/seqscreen_samples.csv
outdir: /absolute/path/results/seqscreen_sensitive
threads: 32
seqscreen_db: /absolute/path/SeqScreenDB_23.4
seqscreen_mode: sensitive
seqscreen_window: true
seqscreen_window_length: 200
seqscreen_window_overlap: 100
seqscreen_hmmscan: true
seqscreen_taxlimit: 25
```

Run with:

```bash
somatem seqscreen --params_file seqscreen.yml
```

## Recommended review order

1. Confirm that input FASTA records are valid and represent the intended sample.
2. Open the portable HTML report for an overview.
3. Review the TSV report and supporting taxonomic assignments.
4. Review functional assignments for the same sequences.
5. Inspect BSAT and VFDB evidence.
6. In sensitive mode, inspect nucleotide and protein alignments and outlier filtering.
7. Trace important calls back to the original full-length sequence.
8. Compare findings with negative controls and independent methods.

## Troubleshooting

### Somatem cannot find the SeqScreen database

Use an absolute path and confirm that the directory is visible from every compute node:

```bash
--seqscreen_db /shared/databases/SeqScreenDB_23.4
```

### The workflow rejects the input

Confirm that the sample sheet uses `sample,fasta`, that each row contains exactly one FASTA file, and that all files have recognized FASTA extensions.

### Sensitive mode is much slower

This is expected because it uses more alignment-intensive steps. Increase allocated resources, run fewer samples concurrently, or use fast mode for initial screening.

### The report contains a concerning hit

Do not interpret the label alone. Review alignment quality, sequence length, genomic context, taxonomic consistency, database entry, and controls. Use an orthogonal confirmatory analysis before making a biological or operational conclusion.

## Source

- [SeqScreen subworkflow](https://github.com/treangenlab/somatem/blob/main/subworkflows/local/seqscreen.nf)
- [Somatem citations](https://github.com/treangenlab/somatem/blob/main/CITATIONS.md)