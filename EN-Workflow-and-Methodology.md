# Workflow and Methodology (`PULGA v1.2.0`)

[← Back to Home](Home) · [Versión en Español](ES-Flujo-Tecnico-y-Metodologia)

---

## 1. Global Pipeline Overview (`nf-metro` — 6 Stages)

![PULGA v1.2.0 Global Transit Network](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_global_en.svg)

| Line | Color | Stage & Scope |
| :--- | :---: | :--- |
| **Preflight & QC** | `#2196F3` | Stage 1: `CHECK_SIFS` → `VALIDATE_INPUTS`, local reuse / adaptive partial download / ENA / SRA, `READ_STATS_INITIAL` & `RUN_NANOPLOT` |
| **Organellar Capture** | `#FF9800` | Stage 2: `DIAMOND_BLASTX` (`--long-reads`), `FILTER_DIAMOND` (Q40), `ANALYZE_DIAMOND_HITS` & `COMPARE_READ_STATS` |
| **Assembly & Filter** | `#4CAF50` | Stage 3: Autocycler / Hifiasm / Flye → `MINIMAP2_SELF` + `DIAMOND_ALIGN` → `FILTER_ASSEMBLY` + Bandage + RefSeq |
| **Polishing & Curation** | `#9C27B0` | Stage 4: `MEDAKA_POLISH` → Preliminary annotation → `CORRECT_HOMOPOLYMER_FRAMESHIFTS` → Re-annotation (`count > 0`) |
| **Rotation & Synteny** | `#E91E63` | Stage 5: `ROTATE_ASSEMBLY` (`trnF`), `COMPARE_ANNOTATIONS` (MITOS2 / MitoFinder / RefSeq), `CHECK_GENE_ORDER` & **BUSCOrg** (*BUSCO Organelles*) |
| **Depth & Reporting** | `#00BCD4` | Stage 6: Depth (`-Q 10`, `-F 2308`), `gbdraw`, `dnadiff`/`NucDiff`, host diagnostics & Final Report TXT/PDF |

---

## 2. Detailed Stage Views & Methodological Notes

### Route 1 — Stages 1 & 2: Gated Preflight, Ingestion, QC & DIAMOND Capture
![Route 1: Stages 1 & 2](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_stage_1_2_en.svg)

- **Strict preflight gating**: no sample starts downloading or processing until `CHECK_SIFS` (skipped in `-profile docker`) and `VALIDATE_INPUTS` succeed.
- **Adaptive partial download (`--enable_partial_download true`)**: requests progressive HTTP `Range` chunks (`1 GB → 2 GB → 5 GB → full`) from ENA (`bin/partial_fetch_and_validate.py`), truncates cleanly on compressed FASTQ/FASTA boundaries (`zlib`), and stops as soon as DIAMOND-estimated organellar depth meets `min_mito_depth` (`30×`).
- **Q40 normalization**: `FILTER_DIAMOND` filters valid hits (`diamond_min_pident = 30`, `diamond_min_length = 30`) and runs `convert_to_fastq.py` to normalize Phred qualities when required by downstream assemblers.

### Route 2 — Stages 3 & 4: De Novo Assembly, Topological Filter, Polishing & BAM Curation
![Route 2: Stages 3 & 4](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_stage_3_4_en.svg)

- **Topological filtering order**: `MINIMAP2_SELF_ALIGNMENT` and `DIAMOND_ALIGN_ASSEMBLY` run **before** `FILTER_ASSEMBLY`, accurately distinguishing unipartite circular chromosomes from multipartite minicircles and writing `assembly_topology.json`. `RUN_BANDAGE_INFO` inspects the filtered graph (`filtered_assembly/bandage_info.txt`).
- **Complementary dual annotation**: **MITOS2** performs *de novo* multi-reference annotation (`Metazoa_RefSeq235`), while **MitoFinder** performs reference-based GenBank annotation.
- **Read-backed homopolymer curation**: executes after polishing and preliminary annotation. A CDS frameshift is repaired only when real BAM pileup evidence at a homopolymer run ($\ge 3$ bp, depth $\ge 5\times$) supports an indel above `--min-indel-frac`. On minus-strand genes, inserted bases are reverse-complemented before writing the curated FASTA and `VCFv4.2`. Synchronized re-annotation triggers only if `count > 0`.

### Route 3 — Stages 5 & 6: `trnF` Rotation, BUSCOrg, Depth, Comparative Genomics & Report
![Route 3: Stages 5 & 6](https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/mito_metro_stage_5_6_en.svg)

- **Multipartite rotation invariant (`ROTATE_ASSEMBLY`)**: in **unipartite** genomes, shifts coordinates (FASTA, BED, GFF3, GenBank) to start at `trnF` on the `+` strand. In **multipartite** genomes, rotates **only** the contig carrying `trnF` and leaves all remaining contigs untouched ($x' = x$).
- **`BUSCOrg` — BUSCO Organelles (`--enable_buscorg true`)**: evaluates each assembled & rotated genome in dual mode (annotated `.faa` peptides + 6-frame FASTA translation) combining **DIAMOND `blastp` (`v2.2.9`) + `HMMER 3.4` (`hmmsearch`)** over calibrated profiles (`nematoda_mt_12.json` and `metazoa_mt_13.json`) plus **`INFERNAL 1.1.5` (`cmsearch`)** for rRNAs/tRNAs.
- **Rigorous depth & read counting**: `CALCULATE_DEPTH` applies `-Q 10` (with automatic `-Q 0` fallback) and `COUNT_MAPPED_READS` counts primary mapped reads via `samtools view -F 2308` (excluding unmapped `0x4`, secondary `0x100`, and supplementary `0x800` alignments).
- **Diagnostic host mapping**: when `hospedador` is provided in `samples.tsv`, maps filtered organellar reads against the host mitogenome in `host_mapping/` to audit potential cross-contamination without subtracting reads before assembly.

---

## 3. Complete Process Matrix (`main.nf` v1.2.0)

| Stage | Process | Module (`modules/local/`) | Container | Key Notes |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `CHECK_SIFS` | `check_sifs.nf` | Host (local) | Skipped when `use_docker_images=true` |
| 1 | `VALIDATE_INPUTS` | `validate_inputs.nf` | `matplotlib` | Gates the DAG; validates IDs & `Metazoa_RefSeq235` |
| 1 (Opt-in) | `PARTIAL_FETCH_ENA_S{1,2,3}` / `PARTIAL_CHECK_DEPTH_S{1,2,3}` | `partial_download.nf` | `matplotlib` / `diamond` | Adaptive HTTP `Range` download (`1→2→5 GB→full`, `30×` cutoff) |
| 1 | `DOWNLOAD_ENA` / `DOWNLOAD_SRA` | `download_ena.nf` / `download_sra.nf` | `enadownloader` / `sra_tools` | `maxForks=2`, 3× retry, automatic fallback |
| 1 | `READ_STATS_INITIAL` / `RUN_NANOPLOT` | `read_stats.nf` | `matplotlib` / `nanoplot` | Initial QC; NanoPlot auto-detects FASTQ/FASTA |
| 2 | `DIAMOND_BLASTX` / `FILTER_DIAMOND` / `ANALYZE_DIAMOND_HITS` | `diamond.nf` / `diamond_analysis.nf` | `diamond` / `matplotlib` | `--long-reads`, Q40, Boxplot + UpSet |
| 2 | `READ_STATS_FILTERED` / `COMPARE_READ_STATS` | `read_stats.nf` | `matplotlib` | Pre- vs post-enrichment QC comparison |
| 3 | `FIRST_ASSEMBLY_{AUTOCYCLER,HIFIASM,FLYE}` | `assemble_*.nf` | `autocycler` / `hifiasm` / `flye` | Autocycler default with platform-specific suites |
| 3 | `MINIMAP2_SELF_ALIGNMENT` / `DIAMOND_ALIGN_ASSEMBLY` / `FILTER_ASSEMBLY` | `circularize.nf` / `filter_assembly.nf` | `minimap2` / `diamond` / `matplotlib` | Unipartite/multipartite classification + `assembly_topology.json` |
| 3 | `RUN_BANDAGE_INFO` / `CIRCULARIZE_ASSEMBLY` | `bandage.nf` / `circularize.nf` | `bandage` / `matplotlib` | Graph & circularization audit |
| 3 | `DOWNLOAD_REFERENCE_MITOGENOME` | `reference_compare.nf` | `matplotlib` | Parallel; automatic Clade 1–5 & Clade C fallback |
| 4 | `MEDAKA_POLISH` | `polishing.nf` | `medaka` | When `polishing=true`; HAC→SUP cascade |
| 4 | `ANNOTATE_ASSEMBLY` / `ANNOTATE_MITOFINDER` | `mitos.nf` / `mitofinder.nf` | `mitos` / `mitohifi-ont` | Dual annotation (MITOS2 `finovl=100` + MitoFinder) |
| 4 | `MAP_DRAFT_*` / `CORRECT_HOMOPOLYMER_FRAMESHIFTS` / `ANNOTATE_*_CURATED` | `homopolymer_curation.nf` | `minimap2` / `samtools` / `medaka` / `mitos` | Real BAM curation + VCFv4.2 + re-annotation if `count > 0` |
| 5 | `ROTATE_ASSEMBLY` / `COMPARE_ANNOTATIONS` / `CHECK_GENE_ORDER` | `rotate_and_shift.nf` / `annotation_compare.nf` / `gene_order.nf` | `mitos` / `matplotlib` | `trnF` rotation, dual comparison & synteny |
| 5–6 | `BUSCORG_PREPARE_CANDIDATES`, `BUSCORG_DIAMOND_SEARCH`, `BUSCORG_EVALUATE`, `BUSCORG_PLOT` | `buscorg.nf` | `mitos` / `diamond` / `matplotlib` | **BUSCOrg** (*BUSCO Organelles*: DIAMOND `v2.2.9` + HMMER 3.4 + INFERNAL 1.1.5) |
| 6 | `MAP_ORIGINAL_*` / `CALCULATE_DEPTH` / `COUNT_MAPPED_READS` / `CALCULATE_ASSEMBLY_STATS` | `depth.nf` | `minimap2` / `samtools` / `matplotlib` | Per-base depth (`-Q 10`), primary reads (`-F 2308`) |
| 6 | `GBDRAW_PLOT` | `gbdraw.nf` | `gbdraw` | Publication circular map PNG (3×) & SVG |
| 6 | `COMPARE_ASSEMBLY_{TO_REFERENCE,DNADIFF,NUCDIFF}` | `reference_compare.nf` | `minimap2` / `mummer4` / `nucdiff` | Comparative genomics, SNPs, indels & SVs |
| 6 | `DOWNLOAD_HOST_MITOGENOME` / `MAP_TO_HOST` / `HOST_SAM_TO_BAM` | `host_mapping.nf` | `matplotlib` / `minimap2` / `samtools` | Optional host contamination diagnostics |
| 6 | `GENERATE_FINAL_REPORT` | `report.nf` | `matplotlib` | Consolidated TXT & PDF executive report |
