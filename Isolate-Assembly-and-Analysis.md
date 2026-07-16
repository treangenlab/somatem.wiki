# Isolate Assembly and Analysis

The `isolate_analysis` workflow performs long-read-first bacterial isolate assembly with Autocycler and Flye. It can optionally perform hybrid assembly using paired short reads within Polypolish and Pypolca polishing. The finalized genome is classified, quality checked, annotated, and analyzed for plasmids, with optional BTyper3 typing.

Unlike the read-based metagenomic workflows, isolate analysis does not run the shared NanoPlot, Deacon, and Chopper preprocessing subworkflow.

## Workflow overview

The workflow performs:

1. Kraken2 classification of the long reads
2. Autocycler long-read subsampling
3. Multiple Flye assemblies
4. Autocycler consensus generation
5. Optional paired-short-read alignment with BWA
6. Optional Polypolish filtering and polishing
7. Optional Pypolca polishing
8. Final FASTA normalization
9. CheckM2 genome-quality assessment
10. MOB-suite plasmid reconstruction and typing
11. Bakta genome annotation
12. Optional BTyper3 analysis (as the authors work with Bacillus often)
13. Portable Somatem isolate-analysis HTML summary report

## Input sample sheet

Use the isolate-specific CSV schema:

```csv
sample,long_reads,short_reads_1,short_reads_2,expected_genome_size,species
isolate_01,/data/isolate_01.long.fastq.gz,,,5.4m,Bacillus_cereus
isolate_02,/data/isolate_02.long.fastq.gz,/data/isolate_02_R1.fastq.gz,/data/isolate_02_R2.fastq.gz,5.4m,Bacillus_cereus
```

### Column definitions

| Column | Required | Description |
|---|---|---|
| `sample` | Yes | Unique sample identifier without spaces |
| `long_reads` | Yes | Long-read FASTQ file |
| `short_reads_1` | For hybrid mode | Forward paired-end short reads |
| `short_reads_2` | For hybrid mode | Reverse paired-end short reads |
| `expected_genome_size` | Recommended | Expected genome size, such as `5.4m` |
| `species` | Optional | Species label used as workflow metadata |

Both short-read columns must be supplied together or both left empty.

## Long-read-only assembly

```bash
somatem isolate_analysis \
    --input isolate_samples.csv \
    --outdir results/isolate_long_read \
    --threads 32
```

Short alias:

```bash
somatem isolate \
    --input isolate_samples.csv \
    --outdir results/isolate_long_read
```

The default is:

```text
hybrid_assembly = false
```

## Hybrid polishing

Enable paired-short-read polishing:

```bash
somatem isolate_analysis \
    --input isolate_samples.csv \
    --outdir results/isolate_hybrid \
    --threads 32 \
    --hybrid_assembly true
```

By default, hybrid mode can run both Polypolish and Pypolca:

```text
run_polypolish = true
run_pypolca = true
pypolca_args = --careful
```

Disable one polishing stage when needed:

```bash
somatem isolate_analysis \
    --input isolate_samples.csv \
    --outdir results/isolate_hybrid \
    --hybrid_assembly true \
    --run_polypolish false \
    --run_pypolca true
```

Pypolca is skipped for a sample when short-read depth is present in metadata and falls below `min_shortread_depth_for_pypolca`, which defaults to 25. The standard CSV does not currently require a depth column, so samples without explicit depth metadata proceed to Pypolca when it is enabled.

## Autocycler settings

| Parameter | Default | Description |
|---|---:|---|
| `--assembler` | `autocycler` | Isolate-assembly strategy |
| `--autocycler_subsamples` | `4` | Number of long-read subsamples |
| `--autocycler_min_read_depth` | `25` | Minimum long-read depth target |
| `--autocycler_seed` | `0` | Base random seed |
| `--autocycler_subsample_depth` | Unset | Optional explicit subsample depth |
| `--autocycler_genome_size` | Unset | Fallback genome size when not in the sample sheet |
| `--autocycler_assemblers` | `flye` | Assemblers used by Autocycler |
| `--autocycler_flye_mode` | Inherits `flye_mode` | Flye read mode |
| `--autocycler_flye_args` | Empty | Additional Flye arguments |

A sample-sheet `expected_genome_size` takes precedence over the fallback `--autocycler_genome_size`.

## Polishing settings

| Parameter | Default | Description |
|---|---|---|
| `--hybrid_assembly` | `false` | Enable paired-short-read polishing |
| `--run_polypolish` | `true` | Run Polypolish when hybrid mode is enabled |
| `--polypolish_args` | Empty | Additional Polypolish arguments |
| `--polypolish_filter_args` | Empty | Additional alignment-filter arguments |
| `--run_pypolca` | `true` | Run Pypolca when hybrid mode is enabled |
| `--pypolca_args` | `--careful` | Pypolca arguments |
| `--min_shortread_depth_for_pypolca` | `25` | Minimum explicit short-read depth |
| `--shortread_mapper` | `bwa` | Short-read mapper |

## Classification, quality, annotation, and typing

### Kraken2

Somatem classifies the long reads before assembly. A custom database can be supplied:

```bash
somatem isolate_analysis \
    --input isolate_samples.csv \
    --outdir results/isolate \
    --kraken2_db /absolute/path/kraken2_db
```

When no custom database is set, Somatem manages its configured Standard-8 database.

### CheckM2

CheckM2 evaluates the finalized isolate assembly. Review both completeness and contamination rather than treating either metric in isolation.

### MOB-suite

MOB-suite reconstructs and characterizes plasmid-associated contigs. Its database is initialized automatically on first use in the configured persistent database area.

### Bakta

Bakta annotates the finalized assembly and produces machine-readable and human-readable annotation files.

Somatem skips Bakta small-ORF prediction by default for isolate analysis. Additional options can be supplied with `--bakta_args`.

### BTyper3

BTyper3 is disabled by default:

```text
run_btyper3 = false
```

Enable it for supported *Bacillus cereus* group isolates:

```bash
somatem isolate_analysis \
    --input isolate_samples.csv \
    --outdir results/isolate_btyper3 \
    --run_btyper3 true
```

BTyper3 is organism-specific and should not be enabled indiscriminately for unrelated bacterial isolates.

## Databases

The isolate workflow uses:

- Kraken2
- CheckM2
- Bakta
- MOB-suite
- BTyper3 resources when BTyper3 is enabled

Prepare the main Somatem-managed databases in advance:

```bash
export SOMATEM_DB_DIR=/shared/databases/somatem

somatem dbs \
    --analysis_type isolate-analysis
```

## Outputs

Major outputs include:

### Assembly

- Finalized isolate assembly FASTA
- Autocycler consensus assembly
- Autocycler graph and output directory
- Intermediate polishing outputs when enabled

### Classification and quality

- Kraken2 report
- CheckM2 quality table

### Annotation

- Bakta TSV
- Bakta JSON
- Bakta GFF3
- Additional Bakta sequence and annotation files

### Plasmids

- MOB-suite contig report
- MOB-typer report
- Mobile-genetic-element report
- Reconstructed plasmid FASTA files

### Typing

- BTyper3 result table when enabled

### Run summary

- Portable isolate-analysis HTML summary
- Nextflow execution records and software versions in `pipeline_info/`

## Parameter-file examples

### Long-read-only

```yaml
input: /absolute/path/isolate_samples.csv
outdir: /absolute/path/results/isolate
threads: 32
data_type: isolate
hybrid_assembly: false
autocycler_subsamples: 4
autocycler_min_read_depth: 25
autocycler_assemblers: flye
flye_mode: nano-hq
run_btyper3: false
```

### Hybrid polishing

```yaml
input: /absolute/path/isolate_samples.csv
outdir: /absolute/path/results/isolate_hybrid
threads: 32
data_type: isolate
hybrid_assembly: true
run_polypolish: true
run_pypolca: true
pypolca_args: --careful
min_shortread_depth_for_pypolca: 25
run_btyper3: false
```

Run with:

```bash
somatem isolate_analysis --params_file isolate.yml
```

## Recommended review order

1. Confirm the Kraken2 classification agrees with the expected isolate.
2. Review Autocycler support for the consensus structure.
3. Check contig count, total assembly size, and circularization status.
4. Compare the assembly before and after short-read polishing when hybrid mode is used.
5. Review CheckM2 completeness and contamination.
6. Examine MOB-suite plasmid assignments.
7. Review Bakta annotation and any organism-specific typing output.

## Troubleshooting

### Hybrid mode reports missing short reads

Both `short_reads_1` and `short_reads_2` are required for every sample in hybrid mode. Confirm that both paths exist and that the CSV contains no empty value for only one mate.

### Autocycler cannot estimate or subsample the genome correctly

Supply `expected_genome_size` in the sample sheet or set `--autocycler_genome_size`.

### Pypolca did not run

Confirm that hybrid mode and `run_pypolca` are enabled. If explicit depth metadata were supplied, verify that the value meets `--min_shortread_depth_for_pypolca`.

### BTyper3 output is empty

Confirm that `--run_btyper3 true` was used and that the isolate belongs to a group supported by BTyper3.

### MOB-suite takes a long time on the first run

Its database may be initializing. Use a persistent, writable `SOMATEM_DB_DIR` so the initialized resource can be reused.

## Source

- [Isolate-analysis subworkflow](https://github.com/treangenlab/somatem/blob/main/subworkflows/local/isolate_analysis.nf)
- [Example isolate sample sheet](https://github.com/treangenlab/somatem/blob/main/assets/samplesheets/isolate_samples.csv)
- [Somatem citations](https://github.com/treangenlab/somatem/blob/main/CITATIONS.md)