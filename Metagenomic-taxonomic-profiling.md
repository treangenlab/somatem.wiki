## Metagenomic taxonomic profiling with Somatem

### Overview
This subworkflow is specifically designed for Long-Read metagenomic sequencing (such as Oxford Nanopore or PacBio). Unlike 16S taxonomic pipelines, this workflow leverages the multiple marker genes through the use of [Lemur](https://github.com/treangenlab/lemur) and [magnet](https://github.com/treangenlab/magnet) to provide finer taxonomic resolution, more often than not achieving species-level identification.

Steps of the metagenomic taxonomic profiling subworkflow:
1. **QC:** The workflow begins with NanoPlot to provide a "before" snapshot of the library. This is crucial for long reads where length distribution is as important as quality.

2. **Read Trimming:** Chopper (the modern successor to NanoFilt) removes low-quality reads (Qscore <= 10) and fragments that are too short to be informative, retaining read >= 250 bps by default.

3. **Marker gene based Profiling:** Traditional "best-hit" classifiers often struggle with the higher error rates of long reads. Lemur is used here because it accounts for these errors and multi-mapped reads to provide a more accurate species-level profile.

4. **Visualization:** The output is piped into Taxburst, transforming the raw abundance tables into interactive, hierarchical diagrams that make it easy to spot dominant taxa and rare biosphere members.

### Usage
Since this is all built on a nextflow subworkflow, you can activate the metagenomic taxonomic profiling through modifying the `assets/meta_tax_sheet.csv` template to your own sample names and files paths. Once that has been done the metagenomic profiling subworkflow can be run with:

```
# activate conda/micromamba env with nexftlow
conda activate nextflow

# change dir to your local Somatem repo
cd Somatem

# run the Somatem metagenomic profiling subworkflow
nextflow run . -param-file assets/meta_tax_params.yaml
```

### Inputs
This should be individual samples without barcodes / adapters / primers. For ONT basecalling with [dorado](https://github.com/nanoporetech/dorado) should remove these by default and demultiplex for you when the `--kit-name` is applied.

### Outputs
The outputs of the Somatem metagenomic taxonomic profiling subworkflow should be the Lemur relative abundance files, magnet species and strain prevalence files, as well as the interactive taxburst krona plots. 

### Issues
If you have any issues with the Somatem metagenomic taxonomic profiling subworkflow or have any enhancement requests, please open an issue in this github with the inclusion of meta_tax_wrkflw in the issue title and we'll do our best to get right back to you!
