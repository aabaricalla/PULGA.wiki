# Outputs and Deliverables (`results/`)

[← Back to Home](Home) · [Versión en Español](ES-Salidas-y-Entregables)

---

## 1. Per-Sample Output Structure (`results/<clade_dir>/<sample_id>/`)

Each processed sample produces an organized directory containing auditable intermediates and publication-ready deliverables:

| Subdirectory / File | Key Contents |
| :--- | :--- |
| `read_stats/` | `{sample_id}_initial_read_stats.{pdf,tsv}`, `{sample_id}_filtered_read_stats.{pdf,tsv}`, pre/post comparison, and `nanoplot/` (when `enable_nanoplot=true`) |
| `diamond/` | `{sample_id}.outfmt6`, Q40-normalized organellar reads (`mt_{sample_id}.fq.gz`), boxplot, UpSet plot, and PCGs/read summary |
| `assembly/` | Raw consensus assembly (`assembly.fasta`, `assembly.gfa`) from Autocycler, Hifiasm, or Flye |
| `filtered_assembly/` | Retained contigs (`filtered_assembly.fasta`, `.gfa`), `assembly_topology.json` (unipartite/multipartite classification), and **`bandage_info.txt`** |
| `circularization/` | Self-alignment PAF (`minimap2 -P -N 50`) and circularization audit report |
| `polishing/` | Medaka-polished consensus (`polished_assembly.fasta`) |
| `mitos_annotation/` | *De novo* MITOS2 annotation (`result.gff`, `result.bed`, `result.gb`, `result.faa`, `result.fas`) |
| `mitofinder_annotation/` | Reference-based multi-contig MitoFinder annotation (`*_mitofinder.{gff,gb,faa,...}`) |
| `homopolymer_curation/` | Draft BAM, repaired indels table (`*_homopolymer_corrections.tsv`), **`VCFv4.2`**, and re-annotation (only when `count > 0`) |
| `rotated/` | Final `trnF`-oriented genome (`FASTA`, `BED`, `GFF3`, `GB`), **`{sample_id}_rotation_info.json`**, and **`{sample_id}_peptides.fasta`** |
| `annotation_comparison/` | **`{sample_id}_annotation_comparison.tsv`** and summary comparing MITOS2 vs MitoFinder vs RefSeq |
| `gene_order/` | Synteny and gene order report relative to `trnF` |
| `buscorg/` | **BUSCOrg** (*BUSCO Organelles*) completeness: `*_buscorg_short_summary.txt`, `*_buscorg_per_gene.tsv`, `*_buscorg_summary.json`, and `*_buscorg_plot.{png,svg}` |
| `depth/` | Sorted/indexed final BAM, per-base depth (`-Q 10`), primary read count (`-F 2308`), and assembly statistics |
| `gbdraw/` | Publication-ready circular genome map (`{sample_id}_mitogenome_plot.png` 3× and `.svg`) |
| `reference_comparison/`, `dnadiff/`, `nucdiff/` | `minimap2 --MD` alignment, identity/coverage, SNPs/indels (MUMmer4), and structural variants (NucDiff) |
| `host_mapping/` | Optional diagnostic mapping to the host mitogenome (sorted BAM + statistics) |
| `{sample_id}_final_report.{txt,pdf}` | Consolidated executive report integrating assembly metrics, topology, rotation, homopolymers, **BUSCOrg**, and dual annotation comparison |

---

## 2. Nextflow Execution Reports (`results/pipeline_info/{run_id}/`)

Every run also writes full Nextflow provenance and resource reports:
- `execution_timeline.html` — Task timeline and bottleneck view.
- `execution_report.html` — Actual CPU, RAM, and I/O usage per process.
- `execution_trace.tsv` — Full audit table of tasks, exit codes, and runtimes.
- `pipeline_dag.html` — Exact DAG executed during the run.
