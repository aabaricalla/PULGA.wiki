# Instalación y Contenedores (`PULGA v1.2.0`)

[← Volver al inicio](Home) · [English version](EN-Installation-and-Containers)

---

## 1. Requisitos del Sistema

- **Nextflow**: versión **`>= 24.04.0`** (verificado con Nextflow `25.10.3`).
- **Java**: OpenJDK **17+** (requerido por Nextflow 24.04+).
- **Motor de contenedores**: **Singularity / Apptainer** (por defecto) o **Docker** (`-profile docker`).

No es necesario instalar manualmente ninguna herramienta bioinformática en el sistema operativo host: todos los procesos se ejecutan dentro de contenedores reproducibles.

---

## 2. Clonado y Descarga Automática de Contenedores y Bases

Las bases de referencia (`Metazoa_RefSeq235` de MITOS2 y las bases DIAMOND por clado) están alojadas en Zenodo ([`10.5281/zenodo.25141159`](https://doi.org/10.5281/zenodo.25141159)). Consulta todos los detalles de construcción y checksums en [Bases de Datos (MITOS2 y DIAMOND)](ES-Bases-de-Datos-MITOS2-y-DIAMOND).

```bash
# 1. Clonar el repositorio
git clone https://github.com/aabaricalla/PULGA.git
cd PULGA

# 2. Verificar qué contenedores SIF o bases faltan
bash bin/download_sifs.sh --check

# 3. Descargar automáticamente los contenedores SIF, Metazoa_RefSeq235 y bases DIAMOND (con verificación SHA-256)
bash bin/download_sifs.sh

# 4. Crear tu tabla de muestras a partir de la plantilla pública
cp config/samples.example.tsv config/samples.tsv
```

> **Ejecución con Docker**: si utilizas `-profile docker`, Nextflow omite automáticamente `CHECK_SIFS` y descarga las imágenes OCI directamente desde los registros públicos configurados en `nextflow.config`.

---

## 3. Inventario de Contenedores SIF

| Contenedor SIF | Herramienta / Rol | Procesos que lo utilizan |
| :--- | :--- | :--- |
| `matplotlib.sif` | Python 3 + Matplotlib + NumPy (stdlib, sin Biopython) | `VALIDATE_INPUTS`, `FILTER_DIAMOND`, `READ_STATS_*`, `COMPARE_READ_STATS`, `ANALYZE_DIAMOND_HITS`, `FILTER_ASSEMBLY`, `CIRCULARIZE_ASSEMBLY`, `COMPARE_ANNOTATIONS`, `CHECK_GENE_ORDER`, `CALCULATE_ASSEMBLY_STATS`, `PARSE_REFERENCE_COMPARISON`, `DOWNLOAD_REFERENCE_*`, `DOWNLOAD_HOST_*`, `PARTIAL_FETCH_ENA_*`, `BUSCORG_PLOT`, `GENERATE_FINAL_REPORT` |
| `diamond.sif` | **DIAMOND v2.2.9** (con soporte `--append`) | `DIAMOND_BLASTX`, `DIAMOND_ALIGN_ASSEMBLY`, `PARTIAL_CHECK_DEPTH_*`, `BUSCORG_DIAMOND_SEARCH` |
| `autocycler.sif` | Autocycler (consenso multi-ensamblador, 12 ensambladores) | `FIRST_ASSEMBLY_AUTOCYCLER` |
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
| `seqkit.sif` | SeqKit v2.8.2 (utilitario opcional) | Uso CLI independiente |

---

## 4. Verificación Rápida (Dry-Run / Stub)

Antes de lanzar datos reales, comprueba que el grafo de Nextflow resuelve correctamente:

```bash
nextflow run main.nf -stub-run
```
