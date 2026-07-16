# Assembly and MAG Recovery

The `assembly_mags` workflow assembles long-read metagenomes, maps reads back to each assembly, recovers metagenome-assembled genomes, evaluates their quality, measures how well the bins represent the community, and annotates bins that pass a configurable completeness threshold.

This is Somatem's most computationally and storage-intensive workflow.

## Workflow overview

The current workflow performs:

1. NanoPlot quality assessment
2. Optional Deacon host depletion
3. Chopper read filtering
4. SingleM profiling of the filtered metagenomic reads
5. TaxBurst interactive visualization
6. Flye metagenome assembly
7. Assembly-graph reporting with AGB
8. Minimap2 read mapping to the assembly
9. SAMtools sorting and coverage calculation
10. MAG binning
11. CheckM2 quality assessment
12. SingleM profiling of recovered bins
13. SingleM appraisal of assembled, binned, unbinned, and unaccounted community signal
14. Pigeon post-hoc comparison of unitigs, contigs, and bins
15. Bakta annotation of bins meeting the completeness threshold
16. Portable Somatem HTML summary report

## Input sample sheet

```csv
sample,fastq_1
sample_01,/absolute/path/sample_01.fastq.gz
sample_02,/absolute/path/sample_02.fastq.gz
```

Each sample is assembled and binned separately.

## Basic usage

```bash
somatem assembly_mags \
    --input samples.csv \
    --outdir results/mags \
    --threads 48
```

Short alias:

```bash
somatem mag \
    --input samples.csv \
    --outdir results/mags \
    --threads 48
```

Use `-resume` after correcting a failed task:

```bash
somatem assembly_mags \
    --input samples.csv \
    --outdir results/mags \
    --threads 48 \
    -resume
```

## Assembly settings

| Parameter | Default | Description |
|---|---|---|
| `--flye_mode` | `nano-hq` | Flye read mode |
| `--sequencing_technology` | `nanopore` | Sequencing-platform metadata |
| `--sample_environment` | `human_gut` | Environment used for host-depletion and binning behavior |
| `--threads` | Auto-detected if unset | Total Somatem CPU budget |

For older or noisier Oxford Nanopore reads, a different Flye mode may be more appropriate. Keep the chosen mode in the run metadata.

## Iterative MAG binning

Pigeon-controlled iterative binning is enabled by default:

```text
mag_iterative_binning_enabled = true
```

The iterative route runs candidate binning with:

- SemiBin2
- MetaBAT2
- VAMB

It evaluates iterations with Pigeon-based selection logic and, by default, produces a DAS Tool consensus set.

### Key iterative-binning parameters

| Parameter | Default | Description |
|---|---:|---|
| `--mag_iterative_binning_enabled` | `true` | Enable iterative multi-binner recovery |
| `--mag_binning_iterations` | `5` | Maximum number of iterations |
| `--mag_iterative_consensus_tool` | `dastool` | Consensus strategy |
| `--mag_iterative_seed_step` | `1` | Seed increment between iterations |
| `--semibin2_random_seed` | `42` | SemiBin2 seed |
| `--metabat2_seed` | `42` | MetaBAT2 seed |
| `--vamb_seed` | `42` | VAMB seed |
| `--vamb_minfasta` | `200000` | VAMB minimum FASTA size |
| `--pigeon_selection_score_mode` | `pigeon_loss` | Iteration-selection score |
| `--pigeon_selection_min_delta_score` | `0.005` | Minimum improvement required |
| `--pigeon_selection_patience` | `2` | Iterations tolerated without sufficient improvement |
| `--pigeon_residual_rebinning` | `false` | Enable residual-contig rebinning |

Example with more iterations:

```bash
somatem assembly_mags \
    --input samples.csv \
    --outdir results/mags_iter10 \
    --threads 48 \
    --mag_binning_iterations 10
```

### Plain SemiBin2 mode

Disable iterative binning to use the single-pass SemiBin2 route:

```bash
somatem assembly_mags \
    --input samples.csv \
    --outdir results/mags_semibin2 \
    --threads 48 \
    --mag_iterative_binning_enabled false
```

Somatem selects the SemiBin2 built-in environment model from `sample_environment`. Supported values in the current configuration include:

```text
human_gut
dog_gut
ocean
soil
cat_gut
human_oral
mouse_gut
pig_gut
built_environment
wastewater
chicken_caecum
global
```

Use a value that matches the sample source as closely as possible.

## MAG quality and annotation

CheckM2 evaluates each recovered bin. Somatem then annotates bins with Bakta only when they meet:

```text
checkm2_completeness_threshold = 80
```

Change the threshold with:

```bash
somatem assembly_mags \
    --input samples.csv \
    --outdir results/mags \
    --checkm2_completeness_threshold 90
```

This parameter controls the annotation gate. It is not, by itself, a complete MAG-quality definition. Contamination, strain heterogeneity, assembly structure, taxonomic consistency, and study-specific quality criteria should also be reviewed.

Additional Bakta options include:

| Parameter | Default | Description |
|---|---|---|
| `--bakta_skip_sorf` | `false` for MAG analysis | Skip small-ORF prediction |
| `--bakta_args` | Empty | Additional Bakta arguments |

## Pigeon and SingleM appraisal

Somatem runs two complementary evaluations after binning:

- **Pigeon** compares k-mer composition across unitigs, contigs, and bins.
- **SingleM appraise** estimates the microbial signal represented by the assembly and bin set, including binned, unbinned, assembled, and unaccounted fractions.

Important Pigeon parameters include:

| Parameter | Default |
|---|---:|
| `--pigeon_ksize` | `17` |
| `--pigeon_scaled` | `1000` |
| `--pigeon_seed` | `42` |
| `--pigeon_top_bins` | `20` |
| `--pigeon_skip_db` | `false` |

Use the reports to identify samples where apparently high-quality individual bins still leave a large fraction of the community unexplained.

## Databases

The MAG workflow uses:

- Deacon host index when host depletion is enabled
- CheckM2 database
- Bakta database
- SingleM metapackage

Prepare them in advance on shared systems:

```bash
export SOMATEM_DB_DIR=/shared/databases/somatem

somatem dbs \
    --analysis_type assembly
```

See [[Database Management]].

## Outputs

Major result classes include:

### Assembly

- Flye assembly FASTA
- Flye GFA assembly graph
- Flye logs and assembly information
- AGB assembly-graph report

### Mapping and coverage

- Minimap2 alignments
- Sorted BAM files
- BAM indexes
- SAMtools coverage tables

### Binning

- Final bin FASTA files
- SemiBin2 CSV/TSV/model outputs in single-pass mode
- Iterative candidate manifest
- Selected-iteration table
- Iteration trajectory
- Iterative summary and HTML report
- DAS Tool consensus bins when enabled
- Iterative command log

### Quality and appraisal

- CheckM2 quality report
- Parsed completeness map
- SingleM read and bin OTU tables
- SingleM appraisal summaries and plots
- Pigeon HTML report and metrics

### Annotation

For bins above the completeness threshold, Bakta can produce:

- GFF3
- GenBank
- EMBL
- nucleotide and protein FASTA files
- TSV and text summaries
- JSON
- PNG and SVG plots
- hypothetical-protein outputs

### Run summary

- Portable assembly-and-MAG-recovery HTML summary
- Nextflow execution report, timeline, trace, DAG, log, and software versions in `pipeline_info/`

## Parameter-file example

Example `mags.yml`:

```yaml
input: /absolute/path/samples.csv
outdir: /absolute/path/results/mags
threads: 48
data_type: metagenomic
sequencing_technology: nanopore
sample_environment: human_gut
flye_mode: nano-hq
minq: 10
minlen: 1000
mag_iterative_binning_enabled: true
mag_binning_iterations: 5
mag_iterative_consensus_tool: dastool
pigeon_selection_score_mode: pigeon_loss
pigeon_selection_min_delta_score: 0.005
pigeon_selection_patience: 2
checkm2_completeness_threshold: 80
```

Run with:

```bash
somatem assembly_mags --params_file mags.yml
```

## Recommended review order

1. Confirm raw and filtered read quality.
2. Review Flye assembly size, contig count, and graph structure.
3. Check mapping rate and coverage distribution.
4. Review the iterative-binning trajectory and selected result.
5. Inspect CheckM2 completeness and contamination.
6. Compare SingleM profiles from reads and bins.
7. Review SingleM appraisal and Pigeon reports.
8. Inspect taxonomy and annotation for biologically important bins.
9. Manually investigate bins with inconsistent taxonomy, coverage, or composition.

## Troubleshooting

### Flye runs out of memory

Reduce concurrent high-memory tasks through the execution profile, request a larger-memory node, or run fewer samples at once. Resume after changing resources.

### Binning produces few or no bins

Check assembly fragmentation, coverage, sample complexity, and `sample_environment`. Compare iterative and single-pass SemiBin2 modes. Low-depth or highly strain-diverse organisms may not form stable bins.

### Bakta does not run for a bin

Check its CheckM2 completeness. Somatem only sends bins meeting `--checkm2_completeness_threshold` to Bakta.

### The run uses too much disk space

Mapping files, iterative candidates, databases, and Nextflow work directories can be large. Place `work/`, databases, and results on appropriate storage. Do not remove `work/` until the run is complete and no longer needs to be resumed.

## Source

- [Assembly and MAG subworkflow](https://github.com/treangenlab/somatem/blob/main/subworkflows/local/assembly_mags.nf)
- [Example MAG sample sheet](https://github.com/treangenlab/somatem/blob/main/assets/samplesheets/mag_samples.csv)
- [Somatem citations](https://github.com/treangenlab/somatem/blob/main/CITATIONS.md)