## 16S taxonomic classification

### Overview
This subworkflow is specifically designed for Long-Read 16S rRNA sequencing (such as Oxford Nanopore or PacBio). Unlike short-read pipelines, this workflow leverages the full length of the 16S gene to provide higher taxonomic resolution, often reaching species-level identification.

Steps of the 16S taxonomic profiling subworkflow:
1. **QC:** The workflow begins with NanoPlot to provide a "before" snapshot of the library. This is crucial for long reads where length distribution is as important as quality.

2. **Read Trimming:** Chopper (the modern successor to NanoFilt) removes low-quality reads (Qscore <= 10) and fragments that are too short to be informative full-length 16S sequences (read length 1,000 < X < 2,000).

3. **16S Profiling:** Traditional "best-hit" classifiers often struggle with the higher error rates of long reads. Emu is used here because it accounts for these errors and multi-mapped reads to provide a more accurate species-level profile.

4. **Visualization:** The output is piped into Taxburst, transforming the raw abundance tables into interactive, hierarchical diagrams that make it easy to spot dominant taxa and rare biosphere members.

### Usage
Since this is all built on a nextflow subworkflow, you can activate the 16S taxonomic profiling through modifying the `assets/16S_sheet.csv` template to your own sample names and files paths. Once that has been done the 16S subworkflow can be run with:

```
# activate conda/micromamba env with nexftlow
conda activate somatem

# run the somatem 16S subworkflow using CLI args
somatem taxonomic-profiling --data_type 16S -i assets/16S_pilot.csv -o /path/to/output_dir

# run the somatem 16S subworkflow using a params.yml file
somatem taxonomic-profiling -param-file assets/16S_params.yaml -o /path/to/output_dir
```

### Inputs
This should be individual samples without barcodes / adapters / primers. For ONT basecalling with [dorado](https://github.com/nanoporetech/dorado) should remove these by default and demultiplex for you when the `--kit-name` is applied.

### Outputs
The outputs of the somatem 16S taxonomic profiling subworkflow should be the emu relative abundance files for each sample as well as the interactive taxburst krona plots. 

### Issues
If you have any issues with the 16S taxonomic profiling subworkflow or have any enhancement requests, please open an issue in this github with the inclusion of 16S_wrkflw in the issue title and we'll do our best to get right back to you!
