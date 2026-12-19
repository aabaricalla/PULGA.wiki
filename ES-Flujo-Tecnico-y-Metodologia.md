# Flujo Técnico y Metodología (`PULGA v1.2.0`)

[← Volver al inicio](Home) · [English version](EN-Workflow-and-Methodology)

---

## 1. Vista Panorámica del Pipeline (`nf-metro` — 6 Etapas)

![Red de Tránsito Global de PULGA v1.2.0](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_global.svg)

| Línea | Color | Etapa y Alcance |
| :--- | :---: | :--- |
| **Ingreso, Preflight y QC** | `#2196F3` | Etapa 1: `CHECK_SIFS` → `VALIDATE_INPUTS`, reuso local / descarga parcial adaptativa / ENA / SRA, `READ_STATS_INITIAL` y `RUN_NANOPLOT` |
| **Captura Organelar** | `#FF9800` | Etapa 2: `DIAMOND_BLASTX` (`--long-reads`), `FILTER_DIAMOND` (Q40), `ANALYZE_DIAMOND_HITS` y `COMPARE_READ_STATS` |
| **Ensamble y Filtrado** | `#4CAF50` | Etapa 3: Autocycler / Hifiasm / Flye → `MINIMAP2_SELF` + `DIAMOND_ALIGN` → `FILTER_ASSEMBLY` + Bandage + RefSeq |
| **Pulido y Curación BAM** | `#9C27B0` | Etapa 4: `MEDAKA_POLISH` → Anotación preliminar → `CORRECT_HOMOPOLYMER_FRAMESHIFTS` → Re-anotación (`count > 0`) |
| **Rotación y Sintenia** | `#E91E63` | Etapa 5: `ROTATE_ASSEMBLY` (`trnF`), `COMPARE_ANNOTATIONS` (MITOS2 / MitoFinder / RefSeq), `CHECK_GENE_ORDER` y **BUSCOrg** (*BUSCO Organelas*) |
| **Cobertura y Reporte** | `#00BCD4` | Etapa 6: Profundidad (`-Q 10`, `-F 2308`), `gbdraw`, `dnadiff`/`NucDiff`, diagnóstico hospedador y Reporte Final TXT/PDF |

---

## 2. Vistas Detalladas por Etapas

### Recorrido 1 — Etapas 1 y 2: Preflight Gateado, Ingesta, QC y Captura DIAMOND
![Recorrido 1: Etapas 1 y 2](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_etapa_1_2.svg)

- **Gateo estricto de preflight**: ninguna muestra inicia descargas ni procesamiento hasta que `CHECK_SIFS` (omitido en `-profile docker`) y `VALIDATE_INPUTS` finalicen con éxito.
- **Descarga parcial adaptativa (`--enable_partial_download true`)**: solicita bloques progresivos (`1 GB → 2 GB → 5 GB → full`) vía HTTP `Range` desde ENA (`bin/partial_fetch_and_validate.py`), trunca exactamente en bordes de registros FASTQ/FASTA comprimidos (`zlib`) y detiene la descarga en cuanto la profundidad estimada por DIAMOND alcanza `min_mito_depth` (`30×`).
- **Normalización Q40**: `FILTER_DIAMOND` filtra hits válidos (`diamond_min_pident = 30`, `diamond_min_length = 30`) y aplica `convert_to_fastq.py` para normalizar calidades cuando es requerido por ensambladores.

### Recorrido 2 — Etapas 3 y 4: Ensamble De Novo, Filtrado Topológico, Pulido y Curación BAM
![Recorrido 2: Etapas 3 y 4](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_etapa_3_4.svg)

- **Orden real de filtrado topológico**: `MINIMAP2_SELF_ALIGNMENT` y `DIAMOND_ALIGN_ASSEMBLY` se ejecutan **antes** de `FILTER_ASSEMBLY`, permitiendo clasificar cromosomas circulares unipartitos vs minicírculos multipartitos y generar `assembly_topology.json`. `RUN_BANDAGE_INFO` inspecciona el grafo filtrado (`filtered_assembly/bandage_info.txt`).
- **Anotación dual complementaria**: **MITOS2** realiza anotación *de novo* basada en múltiples referencias (`Metazoa_RefSeq235`), mientras que **MitoFinder** realiza anotación basada en referencia (GenBank).
- **Curación de homopolímeros guiada por BAM**: corre después del pulido y la anotación preliminar. Un desplazamiento de marco en CDS solo se corrige si el pileup BAM real en la corrida homopolimérica ($\ge 3$ bp, profundidad $\ge 5\times$) respalda la inserción/deleción por encima de `--min-indel-frac`. En genes sobre hebra `-`, la base insertada se traduce a su complemento reverso antes de escribir el FASTA curado y el registro `VCFv4.2`. Solo si `count > 0` dispara re-anotación sincronizada.

### Recorrido 3 — Etapas 5 y 6: Rotación `trnF`, BUSCOrg, Cobertura, Genómica Comparada y Reporte
![Recorrido 3: Etapas 5 y 6](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_etapa_5_6.svg)

- **Invariante de rotación (`ROTATE_ASSEMBLY`)**: en genomas **unipartitos** reorienta y desplaza coordenadas (FASTA, BED, GFF3, GenBank) al inicio de `trnF` en hebra `+`. En genomas **multipartitos**, rota **exclusivamente** el contig que porta `trnF` y deja invariantes ($x' = x$) todos los contigs restantes.
- **`BUSCOrg` — BUSCO Organelas (`--enable_buscorg true`)**: evalúa cada genoma ensamblado y rotado en modo dual (proteínas anotadas `.faa` + traducción en 6 marcos del FASTA) combinando **DIAMOND `blastp` (`v2.2.9`) + `HMMER 3.4` (`hmmsearch`)** sobre perfiles calibrados (`nematoda_mt_12.json` y `metazoa_mt_13.json`) más **`INFERNAL 1.1.5` (`cmsearch`)** para rRNAs/tRNAs.
- **Profundidad y conteo rigurosos**: `CALCULATE_DEPTH` aplica `-Q 10` (con fallback automático `-Q 0`) y `COUNT_MAPPED_READS` cuenta lecturas primarias con `samtools view -F 2308` (excluyendo no mapeadas `0x4`, secundarias `0x100` y suplementarias `0x800`).
- **Mapeo diagnóstico al hospedador**: cuando `hospedador` está definido en `samples.tsv`, audita posible contaminación cruzada en `host_mapping/` sin sustraer lecturas antes del ensamblaje.

---

## 3. Matriz Completa de Procesos (`main.nf` v1.2.0)

| Etapa | Proceso | Módulo (`modules/local/`) | Contenedor | Notas clave |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `CHECK_SIFS` | `check_sifs.nf` | Host (local) | Omitido si `use_docker_images=true` |
| 1 | `VALIDATE_INPUTS` | `validate_inputs.nf` | `matplotlib` | Gatea el DAG; valida IDs y `Metazoa_RefSeq235` |
| 1 (Opt-in) | `PARTIAL_FETCH_ENA_S{1,2,3}` / `PARTIAL_CHECK_DEPTH_S{1,2,3}` | `partial_download.nf` | `matplotlib` / `diamond` | Descarga parcial HTTP `Range` (`1→2→5 GB→full`, corte `30×`) |
| 1 | `DOWNLOAD_ENA` / `DOWNLOAD_SRA` | `download_ena.nf` / `download_sra.nf` | `enadownloader` / `sra_tools` | `maxForks=2`, reintento 3x, fallback automático |
| 1 | `READ_STATS_INITIAL` / `RUN_NANOPLOT` | `read_stats.nf` | `matplotlib` / `nanoplot` | QC inicial; NanoPlot auto-detecta FASTQ/FASTA |
| 2 | `DIAMOND_BLASTX` / `FILTER_DIAMOND` / `ANALYZE_DIAMOND_HITS` | `diamond.nf` / `diamond_analysis.nf` | `diamond` / `matplotlib` | `--long-reads`, Q40, Boxplot + UpSet |
| 2 | `READ_STATS_FILTERED` / `COMPARE_READ_STATS` | `read_stats.nf` | `matplotlib` | Comparativa QC pre vs post enriquecimiento |
| 3 | `FIRST_ASSEMBLY_{AUTOCYCLER,HIFIASM,FLYE}` | `assemble_*.nf` | `autocycler` / `hifiasm` / `flye` | Autocycler por defecto con suites por plataforma |
| 3 | `MINIMAP2_SELF_ALIGNMENT` / `DIAMOND_ALIGN_ASSEMBLY` / `FILTER_ASSEMBLY` | `circularize.nf` / `filter_assembly.nf` | `minimap2` / `diamond` / `matplotlib` | Clasificación uni/multipartita + `assembly_topology.json` |
| 3 | `RUN_BANDAGE_INFO` / `CIRCULARIZE_ASSEMBLY` | `bandage.nf` / `circularize.nf` | `bandage` / `matplotlib` | Auditoría de grafos y circularización |
| 3 | `DOWNLOAD_REFERENCE_MITOGENOME` | `reference_compare.nf` | `matplotlib` | Paralelo; fallback automático Clados 1–5 + Clado C |
| 4 | `MEDAKA_POLISH` | `polishing.nf` | `medaka` | Si `polishing=true`; cascada HAC→SUP |
| 4 | `ANNOTATE_ASSEMBLY` / `ANNOTATE_MITOFINDER` | `mitos.nf` / `mitofinder.nf` | `mitos` / `mitohifi-ont` | Anotación dual (MITOS2 `finovl=100` + MitoFinder) |
| 4 | `MAP_DRAFT_*` / `CORRECT_HOMOPOLYMER_FRAMESHIFTS` / `ANNOTATE_*_CURATED` | `homopolymer_curation.nf` | `minimap2` / `samtools` / `medaka` / `mitos` | Curación BAM real + VCFv4.2 + re-anotación si `count > 0` |
| 5 | `ROTATE_ASSEMBLY` / `COMPARE_ANNOTATIONS` / `CHECK_GENE_ORDER` | `rotate_and_shift.nf` / `annotation_compare.nf` / `gene_order.nf` | `mitos` / `matplotlib` | Rotación `trnF`, comparación dual y sintenia |
| 5–6 | `BUSCORG_PREPARE_CANDIDATES`, `BUSCORG_DIAMOND_SEARCH`, `BUSCORG_EVALUATE`, `BUSCORG_PLOT` | `buscorg.nf` | `mitos` / `diamond` / `matplotlib` | **BUSCOrg** (*BUSCO Organelas*: DIAMOND `v2.2.9` + HMMER 3.4 + INFERNAL 1.1.5) |
| 6 | `MAP_ORIGINAL_*` / `CALCULATE_DEPTH` / `COUNT_MAPPED_READS` / `CALCULATE_ASSEMBLY_STATS` | `depth.nf` | `minimap2` / `samtools` / `matplotlib` | Profundidad (`-Q 10`), lecturas primarias (`-F 2308`) |
| 6 | `GBDRAW_PLOT` | `gbdraw.nf` | `gbdraw` | Mapa circular de publicación PNG (3×) y SVG |
| 6 | `COMPARE_ASSEMBLY_{TO_REFERENCE,DNADIFF,NUCDIFF}` | `reference_compare.nf` | `minimap2` / `mummer4` / `nucdiff` | Genómica comparada, SNPs, indels y SVs |
| 6 | `DOWNLOAD_HOST_MITOGENOME` / `MAP_TO_HOST` / `HOST_SAM_TO_BAM` | `host_mapping.nf` | `matplotlib` / `minimap2` / `samtools` | Diagnóstico opcional de contaminación de hospedador |
| 6 | `GENERATE_FINAL_REPORT` | `report.nf` | `matplotlib` | Reporte ejecutivo consolidado TXT y PDF |
