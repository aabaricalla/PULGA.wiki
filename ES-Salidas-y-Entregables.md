# Salidas y Entregables (`results/`)

[← Volver al inicio](Home) · [English version](EN-Outputs-and-Deliverables)

---

## 1. Estructura de Salidas por Muestra (`results/<clado_dir>/<sample_id>/`)

Cada muestra procesada genera un directorio estructurado con resultados intermedios auditables y entregables finales listos para publicación:

| Subdirectorio / Archivo | Contenido Principal |
| :--- | :--- |
| `read_stats/` | `{sample_id}_initial_read_stats.{pdf,tsv}`, `{sample_id}_filtered_read_stats.{pdf,tsv}`, comparativa pre/post y `nanoplot/` (si `enable_nanoplot=true`) |
| `diamond/` | `{sample_id}.outfmt6`, lecturas organelares filtradas Q40 (`mt_{sample_id}.fq.gz`), boxplot, UpSet plot y tabla PCGs/lectura |
| `assembly/` | Ensamble crudo (`assembly.fasta`, `assembly.gfa`) generado por Autocycler, Hifiasm o Flye |
| `filtered_assembly/` | Contigs retenidos (`filtered_assembly.fasta`, `.gfa`), `assembly_topology.json` (clasificación unipartita/multipartita) y **`bandage_info.txt`** |
| `circularization/` | Auto-alineamiento PAF (`minimap2 -P -N 50`) y reporte de auditoría de circularización |
| `polishing/` | Consenso pulido con Medaka (`polished_assembly.fasta`) |
| `mitos_annotation/` | Anotación *de novo* MITOS2 (`result.gff`, `result.bed`, `result.gb`, `result.faa`, `result.fas`) |
| `mitofinder_annotation/` | Anotación basada en referencia MitoFinder multi-contig (`*_mitofinder.{gff,gb,faa,...}`) |
| `homopolymer_curation/` | BAM del borrador, tabla de indels reparados (`*_homopolymer_corrections.tsv`), **`VCFv4.2`** y re-anotación curada (solo si `count > 0`) |
| `rotated/` | Genoma definitivo rotado a `trnF` (`FASTA`, `BED`, `GFF3`, `GB`), **`{sample_id}_rotation_info.json`** y **`{sample_id}_peptides.fasta`** |
| `annotation_comparison/` | **`{sample_id}_annotation_comparison.tsv`** y resumen comparativo (MITOS2 vs MitoFinder vs RefSeq) |
| `gene_order/` | Reporte de sintenia y orden génico relativo a `trnF` |
| `buscorg/` | Completitud organelar **BUSCOrg** (*BUSCO Organelas*): `*_buscorg_short_summary.txt`, `*_buscorg_per_gene.tsv`, `*_buscorg_summary.json` y gráficos `*_buscorg_plot.{png,svg}` |
| `depth/` | BAM final ordenado e indexado, perfil de profundidad (`-Q 10`), conteo de lecturas primarias (`-F 2308`) y estadísticas del ensamble |
| `gbdraw/` | Mapa circular de publicación (`{sample_id}_mitogenome_plot.png` 3× y `.svg`) |
| `reference_comparison/`, `dnadiff/`, `nucdiff/` | Alineamiento `minimap2 --MD`, identidad/cobertura, SNPs/indels (MUMmer4) y variantes estructurales SVs (NucDiff) |
| `host_mapping/` | Mapeo diagnóstico opcional al mitogenoma del hospedador (BAM ordenado + estadísticas) |
| `{sample_id}_final_report.{txt,pdf}` | Reporte ejecutivo consolidado integrando métricas, topología, rotación, homopolímeros, **BUSCOrg** y comparación dual |

---

## 2. Reportes de Ejecución de Nextflow (`results/pipeline_info/{run_id}/`)

Además de las salidas biológicas, cada corrida produce trazabilidad completa de Nextflow:
- `execution_timeline.html` — Línea de tiempo de tareas y cuellos de botella.
- `execution_report.html` — Uso real de CPU, RAM y E/S por proceso.
- `execution_trace.tsv` — Tabla de auditoría completa de procesos, códigos de salida y tiempos.
- `pipeline_dag.html` — Grafo DAG exacto ejecutado en la corrida.
