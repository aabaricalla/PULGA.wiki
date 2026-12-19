# Parámetros y Perfiles de Ejecución (`nextflow.config` v1.2.0)

[← Volver al inicio](Home) · [English version](EN-Parameters-and-Execution-Profiles)

---

## 1. Ejemplos de Ejecución

```bash
# 1. Verificación instantánea del DAG sin ejecutar herramientas reales
nextflow run main.nf -stub-run

# 2. Ejecución local con Singularity (por defecto) y reanudación automática
nextflow run main.nf --samples_table config/samples.tsv --outdir results -resume

# 3. Ejecución con Docker (omite CHECK_SIFS y usa imágenes OCI)
nextflow run main.nf -profile docker --samples_table config/samples.tsv --outdir results

# 4. Ejecución en clúster HPC (SLURM o LSF)
nextflow run main.nf -profile slurm --queue standard --samples_table config/samples.tsv --outdir results
nextflow run main.nf -profile lsf --queue normal --samples_table config/samples.tsv --outdir results

# 5. Personalizar ensamblador, pulido, curación, BUSCOrg o gen de rotación
nextflow run main.nf \
    --assembler hifiasm \
    --polishing false \
    --correct_homopolymers false \
    --enable_buscorg true \
    --rotation_gene COX1
```

---

## 2. Perfiles Disponibles (`nextflow.config`)

| Perfil | Motor / Contenedores | Comportamiento Clave |
| :--- | :--- | :--- |
| `standard` / `singularity` | Local + Singularity | Montajes automáticos (`get_auto_binds()`) + verificación de SIFs |
| `apptainer` | Local + Apptainer | Equivalente a `singularity` usando Apptainer |
| `docker` | Local + Docker | Activa `use_docker_images = true`, desactiva `auto_download_sifs` y omite `CHECK_SIFS` |
| `lsf` / `slurm` | HPC LSF / SLURM + Singularity | `max_cpus = 16`, `auto_download_sifs = false`, `queueSize = 60`, reintento automático ante códigos OOM/walltime (`140, 143, 137, 104, 134, 139`) |
| `test` | Local + Singularity | Preconfigura `samples_table = config/samples.tsv` y `assembler = "hifiasm"` |

---

## 3. Referencia Completa de Parámetros

| Parámetro | Valor por Defecto | Descripción |
| :--- | :--- | :--- |
| `samples_table` | `${projectDir}/config/samples.tsv` | Tabla de metadatos de muestras |
| `outdir` | `results` | Directorio raíz de resultados |
| `sif_dir` | `${projectDir}/resources/singularity` | Carpeta de imágenes `.sif` |
| `auto_download_sifs` | `true` | Descarga automática de `.sif` faltantes (`false` en `docker`/`lsf`/`slurm`) |
| `use_docker_images` | `false` | Usa imágenes OCI Docker en lugar de `.sif` locales |
| `assembler` | `autocycler` | Ensamblador primario: `autocycler`, `hifiasm` o `flye` |
| `autocycler_subsample_depth` | `25` | Profundidad objetivo por subconjunto en Autocycler |
| `autocycler_min_reads_subset` | `15` | Mínimo de lecturas por subconjunto en Autocycler |
| `autocycler_max_contigs` | `250` | Límite máximo de contigs aceptados por Autocycler |
| `autocycler_assemblers` | `null` | Lista explícita de ensambladores (`null` aplica la suite recomendada según `tipo_dato`) |
| `assembly_filter_mode` | `auto` | Modo de filtrado topológico: `auto`, `circular_only`, `diamond_genes`, `unipartite`, `multipartite`, `all` |
| `min_circle_len` | `800` | Longitud mínima (bp) para retener minicírculos |
| `min_genes_linear` | `1` | Mínimo de PCGs para retener contigs lineales |
| `polishing` | `true` | Activa `MEDAKA_POLISH` |
| `medaka_mode` | `cascade` | `cascade` (HAC → SUP), `sup`, `hac` o `single` |
| `annotator` | `both` | Motor de anotación: `both`, `mitos` (*de novo* multi-referencia) o `mitofinder` (basado en referencia) |
| `rotation_annotator` | `mitos` | Fuente primaria si `annotator="both"`: `mitos` o `mitofinder` |
| `mitofinder_sif` | `null` | Ruta opcional personalizada al SIF de MitoFinder (`null` → `mitohifi-ont.sif`) |
| `genetic_code` | `5` | Código genético maestro (`5` Invertebrados, `2` Vertebrados); heredado por DIAMOND y MITOS2 |
| `diamond_query_gencode` | `null` | Override de código genético para DIAMOND (`null` hereda `genetic_code`) |
| `mitos_gencode` | `null` | Override de código genético para MITOS2 (`null` hereda `genetic_code`) |
| `mitos_refseqver` | `Metazoa_RefSeq235` | Versión de base de referencia MITOS2 |
| `mitos_finovl` | `100` | Solapamiento final permitido en MITOS2 (`--finovl`) |
| `correct_homopolymers` | `true` | Activa curación de homopolímeros guiada por pileup BAM |
| `min_homopolymer_len` | `3` | Longitud mínima de corrida homopolimérica evaluada |
| `min_read_depth` | `5` | Cobertura mínima de lecturas BAM requerida para aplicar corrección |
| `depth_min_mapq` | `10` | MAPQ mínimo en `CALCULATE_DEPTH` (fallback automático a `0`) |
| `rotate_assembly` | `true` | Activa `ROTATE_ASSEMBLY` |
| `rotation_gene` | `trnF` | Gen origen de rotación (unipartito a `trnF`; multipartito solo rota contig objetivo) |
| `diamond_min_pident` | `30` | Identidad mínima (%) en `FILTER_DIAMOND` |
| `diamond_min_length` | `30` | Longitud mínima de alineamiento (aa) en `FILTER_DIAMOND` |
| `filter_iqr_outliers` | `false` | Activa filtro IQR de outliers de identidad en `FILTER_DIAMOND` |
| `enable_nanoplot` | `false` | Ejecuta `RUN_NANOPLOT` sobre las lecturas iniciales (auto-detecta FASTQ/FASTA) |
| `enable_partial_download` | `false` | Activa descarga parcial adaptativa HTTP `Range` (`1 GB → 2 GB → 5 GB → full`) |
| `partial_download_steps` | `1,2,5,full` | Escalones (GB) para la descarga parcial adaptativa |
| `min_mito_depth` | `30` | Profundidad mitocondrial efectiva mínima (×) para detener la descarga parcial |
| `enable_buscorg` | `true` | Ejecuta **BUSCOrg** (*BUSCO Organelas*: DIAMOND + HMMER 3.4 + INFERNAL 1.1.5) |
| `buscorg_lineage` | `auto` | Perfil BUSCOrg: `auto` (`nematoda_mt_12` para nematodos, `metazoa_mt_13` para otros metazoos) o explícito |
| `buscorg_include_rna` | `true` | Incluye evaluación de rRNAs/tRNAs vía Infernal `cmsearch` en BUSCOrg |
| `max_cpus` / `max_memory` / `max_time` | CPUs host / `64.GB` / `72.h` | Límites globales; procesos pesados acotan hilos automáticamente |
| `clean_work` | `false` | Limpieza del subdirectorio de trabajo dedicado si la corrida termina con éxito |

---

## 4. Ensambladores en Autocycler y Combinaciones Recomendadas

**Autocycler** incluye **12 ensambladores** seleccionables vía `--autocycler_assemblers`:
`canu`, `flye`, `hifiasm`, `ilesta`, `lja`, `metamdbg`, `miniasm`, `myloasm`, `nextdenovo`, `plassembler`, `raven`, `redbean`.

Cuando `autocycler_assemblers = null` (valor por defecto), `PULGA` selecciona automáticamente la suite calibrada para cada tipo de lectura:
- **PacBio HiFi (`hifi`)**: `myloasm,flye,miniasm,raven`
- **ONT HQ (`nano-hq`, Q20+/R10)**: `miniasm,hifiasm,flye,redbean`
- **ONT raw (`nano-raw`, R9)**: `miniasm,raven,canu`
- **PacBio raw (`pacbio-raw`, CLR)**: `flye,raven,canu,redbean`
