# Genome Dynamics

The `genome_dynamics` workflow performs joint longitudinal analysis of multiple long-read sequence files with Rhea and renders the resulting assembly graph with Bandage.

All sample-sheet rows are collected into one joint Rhea analysis. This differs from workflows that process each sample independently.

## Intended use

Use this workflow when multiple samples represent related timepoints, conditions, passages, or longitudinal observations and the goal is to examine changes in assembly-graph structure, coverage, or candidate structural variants across the series.

The workflow is not a general substitute for strain-resolved variant calling. Results should be interpreted in the context of coverage, assembly ambiguity, sample composition, and the assumptions of Rhea.

## Workflow overview

The workflow performs:

1. Raw-read quality assessment for each input
2. Optional Deacon host depletion
3. Chopper filtering
4. Final read-quality assessment
5. Collection of all cleaned read files into one ordered analysis
6. Joint Rhea analysis
7. Bandage rendering of the Rhea assembly graph
8. Portable Somatem genome-dynamics HTML summary report

## Input sample sheet

Use one row per timepoint or condition:

```csv
sample,fastq_1
t0,/absolute/path/subject_t0.fastq.gz
t1,/absolute/path/subject_t1.fastq.gz
t2,/absolute/path/subject_t2.fastq.gz
```

Recommended practices:

- Arrange rows in chronological or experimental order.
- Use sample identifiers that clearly encode the timepoint or condition.
- Analyze one logically related series per run.
- Use comparable sequencing and preprocessing procedures across timepoints.
- Avoid combining unrelated subjects in one run unless that is the intended Rhea analysis.

## Basic usage

```bash
somatem genome_dynamics \
    --input timeseries_samples.csv \
    --outdir results/genome_dynamics \
    --threads 32
```

Short alias:

```bash
somatem dynamics \
    --input timeseries_samples.csv \
    --outdir results/genome_dynamics
```

Resume a failed run:

```bash
somatem genome_dynamics \
    --input timeseries_samples.csv \
    --outdir results/genome_dynamics \
    --threads 32 \
    -resume
```

## Preprocessing settings

The workflow uses the standard Somatem preprocessing parameters:

| Parameter | Default | Description |
|---|---:|---|
| `--minq` | `10` | Minimum read quality |
| `--minlen` | `250` | Minimum retained read length |
| `--maxlength` | `30000` | Maximum length used in NanoPlot summaries |
| `--sample_environment` | `human_gut` | Controls host-depletion and environment metadata |
| `--deacon_abs_threshold` | `2` | Deacon absolute threshold |
| `--deacon_rel_threshold` | `0.01` | Deacon relative threshold |

Use the same filtering thresholds for all timepoints in a run.

## Rhea execution

Somatem passes all cleaned read files together to Rhea and supplies the Nextflow task CPU allocation. Rhea writes its analysis into a `metaflye` output directory and returns graph, coverage, alignment, and structural-variant files.

Because all files are analyzed jointly, changing the membership or order of the sample sheet changes the analysis context. Record the exact sample sheet with the results.

## Outputs

Major Rhea outputs include:

- `metaflye/` analysis directory
- `assembly_graph.gfa`
- Bandage metadata
- Base-pair count table
- Edge-coverage tables
- Raw node-coverage table
- Normalized node-coverage table
- Rhea log
- Candidate structural-variant table
- GAF alignment files

Bandage outputs include:

- PNG graph rendering
- SVG graph rendering

Somatem also produces:

- Raw and filtered read-quality outputs
- Portable genome-dynamics HTML summary report
- Software versions and Nextflow execution metadata in `pipeline_info/`

## Interpreting the outputs

### Assembly graph

Open the GFA in Bandage or another graph viewer for interactive exploration. The static PNG and SVG files are useful for a quick overview, but complex graphs usually require interactive filtering and zooming.

### Node and edge coverage

Coverage changes across the graph can indicate differences among timepoints, but they can also arise from sequencing-depth differences, repetitive sequence, mapping ambiguity, or uneven sampling.

### Structural variants

Treat the structural-variant table as a candidate list. Review:

- Supporting read alignments
- Coverage at both breakpoints
- Graph topology
- Repetitive or low-complexity sequence
- Whether the event is present in technical or biological controls
- Whether the same event is reproduced by an independent caller

### GAF files

GAF alignments allow individual sequences or reads to be traced through the graph. They are useful for investigating the evidence behind specific nodes, edges, or candidate changes.

## Parameter-file example

Example `genome_dynamics.yml`:

```yaml
input: /absolute/path/timeseries_samples.csv
outdir: /absolute/path/results/genome_dynamics
threads: 32
data_type: metagenomic
sample_environment: human_gut
sequencing_technology: nanopore
minq: 10
minlen: 1000
deacon_abs_threshold: 2
deacon_rel_threshold: 0.01
```

Run with:

```bash
somatem genome_dynamics --params_file genome_dynamics.yml
```

## Study-design recommendations

- Include sufficient depth at every timepoint.
- Use consistent extraction, library preparation, sequencing chemistry, and basecalling where possible.
- Include negative controls and relevant stable controls.
- Avoid interpreting a graph change caused only by a large depth imbalance as a biological event.
- Run separate series separately when subject-specific dynamics are the goal.
- Preserve the original read files, sample sheet, parameter file, and software-version report.

## Troubleshooting

### Rhea receives the wrong set of files

Check the sample sheet carefully. The workflow intentionally collects every cleaned read file into one joint analysis.

### A timepoint disappears after preprocessing

Compare the raw and final NanoPlot reports and host-depletion output. A strict threshold or host-dominated sample may leave too few reads.

### Bandage rendering fails on a complex graph

The GFA may still be valid. Open it interactively in Bandage, reduce visual complexity with graph filters, and resume the workflow after adjusting resources if a static rendering is required.

### Candidate structural variants are inconsistent

Inspect read support and coverage. Low-depth and repetitive regions are common sources of unstable graph structures and candidate calls.

## Source

- [Genome-dynamics subworkflow](https://github.com/treangenlab/somatem/blob/main/subworkflows/local/genome-dynamics.nf)
- [Rhea module](https://github.com/treangenlab/somatem/blob/main/modules/local/rhea/main.nf)
- [Example longitudinal sample sheet](https://github.com/treangenlab/somatem/blob/main/assets/samplesheets/timeseries_samples.csv)
- [Somatem citations](https://github.com/treangenlab/somatem/blob/main/CITATIONS.md)