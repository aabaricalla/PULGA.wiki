# Parameters and Execution Profiles (`nextflow.config` v1.2.0)

[← Back to Home](Home) · [Versión en Español](ES-Parametros-y-Perfiles)

---

## 1. Execution Examples

```bash
# 1. Instant DAG verification without running real tools
nextflow run main.nf -stub-run

# 2. Local execution with Singularity (default) and checkpoint resumption
nextflow run main.nf --samples_table config/samples.tsv --outdir results -resume

# 3. Docker execution (skips CHECK_SIFS and pulls OCI images)
nextflow run main.nf -profile docker --samples_table config/samples.tsv --outdir results

# 4. HPC cluster execution (SLURM or LSF)
nextflow run main.nf -profile slurm --queue standard --samples_table config/samples.tsv --outdir results
nextflow run main.nf -profile lsf --queue normal --samples_table config/samples.tsv --outdir results

# 5. Customize assembler, polishing, curation, BUSCOrg, or rotation gene
nextflow run main.nf \
    --assembler hifiasm \
    --polishing false \
    --correct_homopolymers false \
    --enable_buscorg true \
    --rotation_gene COX1
```

---

## 2. Available Profiles (`nextflow.config`)

| Profile | Engine / Containers | Key Behavior |
| :--- | :--- | :--- |
| `standard` / `singularity` | Local + Singularity | Automatic bind mounts (`get_auto_binds()`) + SIF preflight check |
| `apptainer` | Local + Apptainer | Equivalent to `singularity` using Apptainer |
| `docker` | Local + Docker | Enables `use_docker_images = true`, disables `auto_download_sifs`, skips `CHECK_SIFS` |
| `lsf` / `slurm` | HPC LSF / SLURM + Singularity | `max_cpus = 16`, `auto_download_sifs = false`, `queueSize = 60`, automatic retry on OOM/walltime exit codes (`140, 143, 137, 104, 134, 139`) |
| `test` | Local + Singularity | Preconfigures `samples_table = config/samples.tsv` and `assembler = "hifiasm"` |

---

## 3. Complete Parameter Reference

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `samples_table` | `${projectDir}/config/samples.tsv` | Sample metadata TSV |
| `outdir` | `results` | Root output directory |
| `sif_dir` | `${projectDir}/resources/singularity` | Directory for `.sif` images |
| `auto_download_sifs` | `true` | Auto-download missing `.sif` images (`false` in `docker`/`lsf`/`slurm`) |
| `use_docker_images` | `false` | Use OCI Docker images instead of local `.sif` files |
| `assembler` | `autocycler` | Primary assembler: `autocycler`, `hifiasm`, or `flye` |
| `autocycler_subsample_depth` | `25` | Target depth per Autocycler subsample |
| `autocycler_min_reads_subset` | `15` | Minimum reads per Autocycler subsample |
| `autocycler_max_contigs` | `250` | Maximum contigs accepted by Autocycler |
| `autocycler_assemblers` | `null` | Explicit assembler list (`null` selects the tested suite for `tipo_dato`) |
| `assembly_filter_mode` | `auto` | Topological filter mode: `auto`, `circular_only`, `diamond_genes`, `unipartite`, `multipartite`, `all` |
| `min_circle_len` | `800` | Minimum length (bp) to retain minicircles |
| `min_genes_linear` | `1` | Minimum PCGs required to retain linear contigs |
| `polishing` | `true` | Enable `MEDAKA_POLISH` |
| `medaka_mode` | `cascade` | `cascade` (HAC → SUP), `sup`, `hac`, or `single` |
| `annotator` | `both` | Annotation engine: `both`, `mitos` (*de novo* multi-reference), or `mitofinder` (reference-based) |
| `rotation_annotator` | `mitos` | Primary source when `annotator="both"`: `mitos` or `mitofinder` |
| `mitofinder_sif` | `null` | Optional custom path to MitoFinder SIF (`null` → `mitohifi-ont.sif`) |
| `genetic_code` | `5` | Master genetic code (`5` Invertebrate MT, `2` Vertebrate MT); inherited by DIAMOND and MITOS2 |
| `diamond_query_gencode` | `null` | Genetic code override for DIAMOND (`null` inherits `genetic_code`) |
| `mitos_gencode` | `null` | Genetic code override for MITOS2 (`null` inherits `genetic_code`) |
| `mitos_refseqver` | `Metazoa_RefSeq235` | MITOS2 reference database version |
| `mitos_finovl` | `100` | Final overlap threshold in MITOS2 (`--finovl`) |
| `correct_homopolymers` | `true` | Enable BAM pileup-guided homopolymer frameshift curation |
| `min_homopolymer_len` | `3` | Minimum homopolymer run length evaluated |
| `min_read_depth` | `5` | Minimum BAM read depth required to apply a correction |
| `depth_min_mapq` | `10` | Minimum MAPQ in `CALCULATE_DEPTH` (automatic fallback to `0`) |
| `rotate_assembly` | `true` | Enable `ROTATE_ASSEMBLY` |
| `rotation_gene` | `trnF` | Rotation origin gene (unipartite rotated to `trnF`; multipartite rotates only target contig) |
| `diamond_min_pident` | `30` | Minimum identity (%) in `FILTER_DIAMOND` |
| `diamond_min_length` | `30` | Minimum alignment length (aa) in `FILTER_DIAMOND` |
| `filter_iqr_outliers` | `false` | Enable IQR identity outlier filtering in `FILTER_DIAMOND` |
| `enable_nanoplot` | `false` | Run `RUN_NANOPLOT` on initial reads (auto-detects FASTQ/FASTA) |
| `enable_partial_download` | `false` | Enable adaptive HTTP `Range` partial download (`1 GB → 2 GB → 5 GB → full`) |
| `partial_download_steps` | `1,2,5,full` | Chunk sizes (GB) for adaptive partial download |
| `min_mito_depth` | `30` | Minimum effective organellar depth (×) to stop partial fetching |
| `enable_buscorg` | `true` | Run **BUSCOrg** (*BUSCO Organelles*: DIAMOND + HMMER 3.4 + INFERNAL 1.1.5) |
| `buscorg_lineage` | `auto` | BUSCOrg profile: `auto` (`nematoda_mt_12` for nematodes, `metazoa_mt_13` for other metazoans) or explicit |
| `buscorg_include_rna` | `true` | Include rRNA/tRNA evaluation via Infernal `cmsearch` in BUSCOrg |
| `max_cpus` / `max_memory` / `max_time` | host CPUs / `64.GB` / `72.h` | Global resource limits; heavy processes automatically cap thread counts |
| `clean_work` | `false` | Remove dedicated work directory on successful completion |

---

## 4. Autocycler Assemblers & Tested Read-Type Suites

**Autocycler** ships with **12 assemblers** selectable via `--autocycler_assemblers`:
`canu`, `flye`, `hifiasm`, `ilesta`, `lja`, `metamdbg`, `miniasm`, `myloasm`, `nextdenovo`, `plassembler`, `raven`, `redbean`.

When `autocycler_assemblers = null` (default), `PULGA` automatically applies a calibrated suite for each sequencing subtype:
- **PacBio HiFi (`hifi`)**: `myloasm,flye,miniasm,raven`
- **ONT HQ (`nano-hq`, Q20+/R10)**: `miniasm,hifiasm,flye,redbean`
- **ONT raw (`nano-raw`, R9)**: `miniasm,raven,canu`
- **PacBio raw (`pacbio-raw`, CLR)**: `flye,raven,canu,redbean`
