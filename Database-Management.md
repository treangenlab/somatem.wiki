# Database Management

Somatem can automatically fetch or stage most databases needed by its read-based, taxonomic-profiling, MAG-recovery, and isolate-analysis workflows. The `pre_download_databases` command allows these resources to be prepared before a production run.

SeqScreen is the major exception: its database must be installed separately and supplied with `--seqscreen_db`.

## Why pre-download databases?

Pre-downloading is useful when:

- Compute nodes do not have internet access
- A cluster requires downloads to occur on a login or data-transfer node
- Multiple users share a common database installation
- Large production runs should not wait for first-use downloads
- You want to verify storage requirements before analysis

## Set a persistent database directory

The recommended method is:

```bash
export SOMATEM_DB_DIR=/shared/databases/somatem
```

Create the directory and ensure that it is writable during installation and readable from every compute node.

For unified database resources:

```bash
export SOMATEM_UNIFIED_DB_DIR=/shared/databases/somatem/unified
```

## Pre-download by workflow

### 16S profiling

```bash
somatem dbs \
    --analysis_type taxonomic-profiling \
    --data_type 16S
```

This prepares the Emu database.

### Metagenomic profiling with Sylph

```bash
somatem dbs \
    --analysis_type taxonomic-profiling \
    --data_type metagenomic \
    --taxonomic_profiler sylph \
    --sylph_taxonomic_group prokaryotic
```

Other standard Sylph groups:

```bash
--sylph_taxonomic_group viral
--sylph_taxonomic_group fungal
--sylph_taxonomic_group all
```

A custom Sylph database can be supplied directly during analysis and does not need to be downloaded by Somatem:

```bash
--sylph_db /absolute/path/custom.syldb
```

### Metagenomic profiling with LEMUR and MAGnet

```bash
somatem dbs \
    --analysis_type taxonomic-profiling \
    --data_type metagenomic \
    --taxonomic_profiler lemur-magnet
```

### Metagenomic profiling with Kraken2

```bash
somatem dbs \
    --analysis_type taxonomic-profiling \
    --data_type metagenomic \
    --taxonomic_profiler kraken2
```

When `--kraken2_db` is not supplied, Somatem prepares its configured Standard-8 database.

### Metagenomic profiling with SingleM

```bash
somatem dbs \
    --analysis_type taxonomic-profiling \
    --data_type metagenomic \
    --taxonomic_profiler singlem
```

### Assembly and MAG recovery

```bash
somatem dbs \
    --analysis_type assembly
```

This prepares the databases needed for the configured MAG workflow, including CheckM2, Bakta, and SingleM. A Deacon host index is also prepared when the selected sample environment activates host depletion.

### Isolate analysis

```bash
somatem dbs \
    --analysis_type isolate-analysis
```

This prepares the configured Kraken2, CheckM2, and Bakta resources. MOB-suite initializes its own persistent database on first use.

## Host-depletion indexes

Somatem uses Deacon for supported host-associated non-16S workflows.

Default resolution:

| Sample environment | Index |
|---|---|
| Contains `human` | `panhuman-1` |
| Contains `mouse` | `panmouse-1` |
| Other environments | Deacon skipped |

Prepare a human-associated assembly setup:

```bash
somatem dbs \
    --analysis_type assembly \
    --sample_environment human_gut
```

Prepare a mouse-associated setup:

```bash
somatem dbs \
    --analysis_type assembly \
    --sample_environment mouse_gut
```

A custom Deacon index path can be supplied with `--deacon_index`.

## Database summary

| Workflow | Managed resources |
|---|---|
| Preprocessing | Deacon index when enabled |
| 16S | Emu |
| Sylph profiling | Selected Sylph database |
| LEMUR + MAGnet | LEMUR database and taxonomy |
| Kraken2 profiling | Standard-8 unless a custom database is supplied |
| SingleM profiling | SingleM metapackage |
| MAG recovery | CheckM2, Bakta, SingleM, and optional Deacon |
| Isolate analysis | Kraken2, CheckM2, Bakta; MOB-suite initializes on first use |
| SeqScreen | Not automatically downloaded; install separately |

## Important database parameters

| Parameter | Purpose |
|---|---|
| `--db_base_dir` | Root Somatem database directory |
| `--deacon_db` | Deacon database directory |
| `--emu_db` | Emu database directory |
| `--lemur_db` | LEMUR database directory |
| `--lemur_taxonomy` | LEMUR taxonomy table |
| `--kraken2_db` | Optional custom Kraken2 database |
| `--kraken2_standard8_db` | Managed Standard-8 location |
| `--sylph_db` | Optional custom Sylph `.syldb` |
| `--sylph_taxonomic_group` | Standard Sylph collection |
| `--checkm2_db` | CheckM2 database directory |
| `--bakta_db` | Bakta database directory |
| `--singlem_db` | SingleM database directory |
| `--singlem_metapackage` | Expected SingleM metapackage filename |
| `--mob_suite_db` | Persistent MOB-suite database directory |
| `--seqscreen_db` | Separately installed SeqScreen database |

## Parameter-file example

Example `databases.yml` for a shared MAG installation:

```yaml
analysis_type: assembly
data_type: metagenomic
sample_environment: human_gut
db_base_dir: /shared/databases/somatem
checkm2_db: /shared/databases/somatem/checkm2_db
bakta_db: /shared/databases/somatem/bakta_db
singlem_db: /shared/databases/somatem/singlem_db
deacon_db: /shared/databases/somatem/deacon
```

Run with:

```bash
somatem pre_download_databases --params_file databases.yml
```

The shorter alias is:

```bash
somatem dbs --params_file databases.yml
```

## Software-environment caches

Database storage is separate from Conda and Micromamba package caches.

Recommended shared or persistent settings:

```bash
export NXF_CONDA_CACHEDIR=/shared/software/somatem/conda_cache
export MAMBA_ROOT_PREFIX=/shared/software/somatem/micromamba
```

These settings avoid repeatedly creating the same environments in user home directories.

## Offline and HPC installation pattern

1. Set `SOMATEM_DB_DIR` to shared storage.
2. Run `somatem dbs` on a node with internet access.
3. Confirm that the expected database directories are populated.
4. Make the completed database tree read-only for routine users if appropriate.
5. Confirm that compute nodes can read the same absolute paths.
6. Run a small test workflow.
7. Preserve the parameter file and database version information with the project.

## Updating databases

Database updates can change taxonomic and functional results. Do not silently replace a database in the middle of a study.

Recommended practice:

- Store major database releases in versioned directories.
- Record the database path and release in each run's parameter file.
- Complete a study with a consistent database unless a planned reanalysis is performed.
- Re-run controls when changing databases.
- Keep older databases until important analyses are reproducible.

## Troubleshooting

### A database downloads into the repository

Set `SOMATEM_DB_DIR` before running Somatem:

```bash
export SOMATEM_DB_DIR=/shared/databases/somatem
```

### Compute nodes cannot see the database

Use an absolute path on a filesystem mounted consistently across login and compute nodes.

### A download is repeated

Check whether the configured path changed, whether the previous download completed, and whether the process has permission to read the existing files.

### SeqScreen is not downloaded by `somatem dbs`

This is expected. Install the SeqScreen database separately and provide its directory with `--seqscreen_db`.

### A custom Kraken2 or Sylph database is ignored

Confirm that the command includes `--kraken2_db` or `--sylph_db`. A custom Sylph database overrides the standard group selection.

## Source

- [Database-download subworkflow](https://github.com/treangenlab/somatem/blob/main/subworkflows/local/download_databases.nf)
- [Database pre-download entry workflow](https://github.com/treangenlab/somatem/blob/main/subworkflows/local/utils/pre_download_databases.nf)
- [Somatem configuration](https://github.com/treangenlab/somatem/blob/main/nextflow.config)