# Desarrollo, Scripts Auxiliares y Tests (`PULGA v1.2.0`)

[← Volver al inicio](Home) · [English version](EN-Development-Scripts-and-Tests)

---

## 1. Suite Automatizada de Pruebas Unitarias (`tests/test_core_pipeline_scripts.py`)

Valida automáticamente las invariantes críticas de los scripts centrales de `PULGA` sin requerir archivos FASTQ pesados:
- **`rotate_and_shift.py`**: rotación orientada a `trnF` en unipartitos, preservación de genes que cruzan el origen circular y **regla multipartita** (rotar únicamente el contig que porta `trnF` y dejar intactos todos los demás contigs en FASTA, BED, GFF3 y GenBank).
- **`compare_annotations_all.py`**: normalización de isoaceptores (`trnD`, `16S`, `trnL1/2`, `trnS1/2`) y comparación MITOS2 vs MitoFinder vs RefSeq.
- **`filter_assembly_contigs.py`**: clasificación topológica unipartita vs multipartita y emisión de `assembly_topology.json`.
- **`correct_homopolymer_frameshifts.py`**: manejo de hebra negativa (complemento reverso), evidencia de pileup BAM y emisión de VCFv4.2.
- **`validate_pipeline_inputs.py`**, **`partial_fetch_and_validate.py`**, **`run_buscorg.py`** y **`update_diamond_db.py`**: validación de entradas, descarga parcial adaptativa, **BUSCOrg** (*BUSCO Organelas*) y actualización incremental DIAMOND.

```bash
# 1. Pruebas unitarias dentro de mitos.sif (incluye Biopython)
singularity exec -B . resources/singularity/mitos.sif \
    python3 -m unittest discover -s tests -p "test_core_pipeline_scripts.py" -v

# 2. Verificación completa del DAG de Nextflow (sin datos reales)
nextflow run main.nf -stub-run

# 3. Verificación de sintaxis (espejo de GitHub Actions CI)
python3 -m py_compile bin/*.py scripts/*.py tests/test_core_pipeline_scripts.py
bash -n bin/download_sifs.sh && bash -n bin/render_metro_map.sh
```

---

## 2. Scripts Auxiliares Offline en `bin/`

Scripts fuera del grafo DAG principal de `main.nf` para mantenimiento, benchmarking y diagnóstico:

| Categoría | Script (`bin/`) | Propósito |
| :--- | :--- | :--- |
| **Diagramas `nf-metro`** | `render_metro_map.sh` | Renderiza los 8 mapas `.mmd` de `docs/images/` (ES/EN) en `.svg`, `.png`, `_animated.svg` e `_interactive.html` |
| **Bases de datos** | `build_clade_protein_databases.py`, `build_mitos2_auxinfo.py`, `update_diamond_db.py`, `build_buscorg_hmms.py` | Construcción de bases DIAMOND por clado, `auxinfo.json` de `Metazoa_RefSeq235`, perfiles HMM de **BUSCOrg** y `--append` incremental |
| **Benchmarking** | `benchmark_autocycler_pacbio.{py,sh}` | Calibración de combinaciones de ensambladores en Autocycler |
| **Diagnóstico** | `analyze_diamond_multigene_reads.py`, `export_annotation_comparison.py` | Auditoría offline de lecturas multigen y exportación de comparativas de anotación |
| **Gráficos y sintenia** | `run_standalone_gbdraw.py`, `plot_synteny_genbank.py`, `plot_multi_synteny.py` | Regeneración autónoma de mapas circulares `gbdraw` y gráficos de sintenia multi-especie |
| **Utilidades** | `repair_fastq.py`, `adjust_depth_for_curated.py`, `test_curated_annotation.sh`, `run_gbdraw_curated.sh` | Saneamiento FASTQ Q40 y pruebas aisladas de curación |

---

## 3. Suite de Minería y Análisis de Cohorte (`scripts/`)

Herramientas modulares para proyectos de escala de cohorte:

- **`1_fetch_nematode_longreads.py`** (+ `nematode_taxonomy.py`): minería incremental y deduplicada en **NCBI-SRA** y **CNCB-GSA** con clasificación oficial por clados (Clados 1–5 + Clado C).
- **`2_generate_mito_samplesheet.py`**: transforma metadatos en tablas `samples.tsv` listas para `PULGA` (detección automática de `hifi`/`pacbio-raw`/`nano-hq`/`nano-raw` y particionado en lotes).
- **`3_summarize_metadata_plots.py`**: dashboard gráfico de 6 paneles (300 DPI) y reporte de sesgos taxonómicos.
- **`analyze_mito_cohort.py` y `plot_mito_cohort.py`**: agregan métricas finales de múltiples corridas de `PULGA` (longitudes, cobertura, PCGs, topología, **BUSCOrg** y distancias contra RefSeq) y generan gráficos comparativos de cohorte.
- **`render_pipeline_flowchart.py`**: genera los diagramas de arquitectura en alta resolución (ES/EN).
