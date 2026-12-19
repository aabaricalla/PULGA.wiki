# Installation and Containers (`PULGA v1.2.0`)

[← Back to Home](Home) · [Versión en Español](ES-Instalacion-y-Contenedores)

---

## 1. System Requirements

- **Nextflow**: version **`>= 24.04.0`** (verified with Nextflow `25.10.3`).
- **Java**: OpenJDK **17+** (required by Nextflow 24.04+).
- **Container engine**: **Singularity / Apptainer** (default) or **Docker** (`-profile docker`).

No manual bioinformatics software installation is required on the host OS: every pipeline process runs inside reproducible containers.

---

## 2. Clone and Automated Container & Database Setup

Reference databases (`Metazoa_RefSeq235` for MITOS2 and clade-specific DIAMOND databases) are hosted on Zenodo ([`10.5281/zenodo.25141159`](https://doi.org/10.5281/zenodo.25141159)). See [Reference Databases (MITOS2 and DIAMOND)](EN-Reference-Databases-MITOS2-and-DIAMOND) for build details and SHA-256 checksums.

```bash
# 1. Clone the repository
git clone https://github.com/aabaricalla/PULGA.git
cd PULGA

# 2. Check which SIF containers or databases are missing
bash bin/download_sifs.sh --check

# 3. Automatically download all SIF containers, Metazoa_RefSeq235, and DIAMOND DBs (with SHA-256 verification)
bash bin/download_sifs.sh

# 4. Create your sample sheet from the public template
cp config/samples.example.tsv config/samples.tsv
```

> **Docker execution**: when running with `-profile docker`, Nextflow automatically skips `CHECK_SIFS` and pulls OCI images directly from the public registries configured in `nextflow.config`.

---

## 3. SIF Container Inventory

| SIF Container | Tool / Role | Processes |
| :--- | :--- | :--- |
| `matplotlib.sif` | Python 3 + Matplotlib + NumPy (stdlib, no Biopython) | `VALIDATE_INPUTS`, `FILTER_DIAMOND`, `READ_STATS_*`, `COMPARE_READ_STATS`, `ANALYZE_DIAMOND_HITS`, `FILTER_ASSEMBLY`, `CIRCULARIZE_ASSEMBLY`, `COMPARE_ANNOTATIONS`, `CHECK_GENE_ORDER`, `CALCULATE_ASSEMBLY_STATS`, `PARSE_REFERENCE_COMPARISON`, `DOWNLOAD_REFERENCE_*`, `DOWNLOAD_HOST_*`, `PARTIAL_FETCH_ENA_*`, `BUSCORG_PLOT`, `GENERATE_FINAL_REPORT` |
| `diamond.sif` | **DIAMOND v2.2.9** (with `--append` support) | `DIAMOND_BLASTX`, `DIAMOND_ALIGN_ASSEMBLY`, `PARTIAL_CHECK_DEPTH_*`, `BUSCORG_DIAMOND_SEARCH` |
| `autocycler.sif` | Autocycler (multi-assembler consensus, 12 assemblers) | `FIRST_ASSEMBLY_AUTOCYCLER` |
| `hifiasm.sif` | Hifiasm v0.25.0 | `FIRST_ASSEMBLY_HIFIASM` |
| `flye.sif` | Flye v2.9.3 | `FIRST_ASSEMBLY_FLYE` |
| `minimap2.sif` | Minimap2 v2.24 | `MINIMAP2_SELF_ALIGNMENT`, `MAP_DRAFT_*`, `MAP_ORIGINAL_*`, `COMPARE_ASSEMBLY_TO_REFERENCE`, `MAP_TO_HOST` |
| `samtools.sif` | Samtools v1.15 | `SAM_TO_SORTED_BAM_*`, `CALCULATE_DEPTH`, `COUNT_MAPPED_READS`, `HOST_SAM_TO_BAM` |
| `medaka.sif` | Medaka v1.7.2 + `pysam` | `MEDAKA_POLISH`, `CORRECT_HOMOPOLYMER_FRAMESHIFTS` |
| `mitos.sif` | MITOS2 v2.1.10 + Biopython + **HMMER 3.4** + **INFERNAL 1.1.5** | `ANNOTATE_ASSEMBLY`, `ANNOTATE_CURATED_ASSEMBLY`, `ROTATE_ASSEMBLY`, `BUSCORG_PREPARE_CANDIDATES`, `BUSCORG_EVALUATE` |
| `mitohifi-ont.sif` | MitoFinder | `ANNOTATE_MITOFINDER`, `ANNOTATE_MITOFINDER_CURATED` |
| `gbdraw.sif` | gbdraw v0.11.0 + CairoSVG | `GBDRAW_PLOT` |
| `bandage.sif` | Bandage v0.8.1 | `RUN_BANDAGE_INFO` |
| `mummer4.sif` | MUMmer4 `dnadiff` v4.0.0 | `COMPARE_ASSEMBLY_DNADIFF` |
| `nucdiff.sif` | NucDiff v2.0.3 | `COMPARE_ASSEMBLY_NUCDIFF` |
| `nanoplot.sif` | NanoPlot v1.42.0 | `RUN_NANOPLOT` |
| `enadownloader.sif` | Sanger ENA downloader v2.3.5 | `DOWNLOAD_ENA` |
| `sra_tools.sif` | NCBI SRA Toolkit v3.1.1 | `DOWNLOAD_SRA` |
| `seqkit.sif` | SeqKit v2.8.2 (optional utility) | Standalone CLI use |

---

## 4. Instant Verification (Stub Run)

Verify the Nextflow DAG resolves cleanly before running real sequencing data:

```bash
nextflow run main.nf -stub-run
```
