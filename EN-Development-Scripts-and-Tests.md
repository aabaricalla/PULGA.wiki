# Development, Auxiliary Scripts and Tests (`PULGA v1.2.0`)

[← Back to Home](Home) · [Versión en Español](ES-Desarrollo-Scripts-y-Tests)

---

## 1. Automated Unit Test Suite (`tests/test_core_pipeline_scripts.py`)

Validates core biological and engineering invariants of `PULGA` scripts without heavy sequencing data:
- **`rotate_and_shift.py`**: `trnF`-oriented rotation in unipartite genomes, preservation of origin-spanning features, and the **multipartite invariant** (rotating only the contig carrying `trnF` while leaving all other contigs unchanged across FASTA, BED, GFF3, and GenBank).
- **`compare_annotations_all.py`**: isoacceptor normalization (`trnD`, `16S`, `trnL1/2`, `trnS1/2`) and MITOS2 vs MitoFinder vs RefSeq comparison.
- **`filter_assembly_contigs.py`**: unipartite vs multipartite topological classification and `assembly_topology.json` emission.
- **`correct_homopolymer_frameshifts.py`**: minus-strand reverse-complement handling, BAM pileup evidence, and `VCFv4.2` output.
- **`validate_pipeline_inputs.py`**, **`partial_fetch_and_validate.py`**, **`run_buscorg.py`**, and **`update_diamond_db.py`**: input validation, adaptive partial download, **BUSCOrg** (*BUSCO Organelles*), and incremental DIAMOND `--append`.

```bash
# 1. Run unit tests inside mitos.sif (includes Biopython)
singularity exec -B . resources/singularity/mitos.sif \
    python3 -m unittest discover -s tests -p "test_core_pipeline_scripts.py" -v

# 2. Instant Nextflow DAG stub verification
nextflow run main.nf -stub-run

# 3. Syntax checks (mirroring GitHub Actions CI)
python3 -m py_compile bin/*.py scripts/*.py tests/test_core_pipeline_scripts.py
bash -n bin/download_sifs.sh && bash -n bin/render_metro_map.sh
```

---

## 2. Offline Auxiliary Scripts in `bin/`

Utilities outside the main `main.nf` DAG for maintenance, benchmarking, and diagnostics:

| Category | Script (`bin/`) | Purpose |
| :--- | :--- | :--- |
| **`nf-metro` diagrams** | `render_metro_map.sh` | Renders all 8 `.mmd` maps in `docs/images/` (ES/EN) into `.svg`, `.png`, `_animated.svg`, and `_interactive.html` |
| **Database builders** | `build_clade_protein_databases.py`, `build_mitos2_auxinfo.py`, `update_diamond_db.py`, `build_buscorg_hmms.py` | Build clade DIAMOND DBs, `Metazoa_RefSeq235` `auxinfo.json`, **BUSCOrg** HMM profiles, and incremental `--append` updates |
| **Benchmarking** | `benchmark_autocycler_pacbio.{py,sh}` | Calibrate Autocycler assembler combinations |
| **Diagnostics** | `analyze_diamond_multigene_reads.py`, `export_annotation_comparison.py` | Offline audit of multi-gene long reads and batch annotation comparisons |
| **Plots & synteny** | `run_standalone_gbdraw.py`, `plot_synteny_genbank.py`, `plot_multi_synteny.py` | Standalone `gbdraw` circular plots and multi-species synteny plots |
| **Utilities** | `repair_fastq.py`, `adjust_depth_for_curated.py`, `test_curated_annotation.sh`, `run_gbdraw_curated.sh` | Q40 FASTQ repair and isolated curation checks |

---

## 3. Mining & Cohort Analysis Suite (`scripts/`)

Modular tools for large-scale organellar genomics cohorts:

- **`1_fetch_nematode_longreads.py`** (+ `nematode_taxonomy.py`): incremental, deduplicated metadata mining from **NCBI-SRA** and **CNCB-GSA** with official clade classification (Clades 1–5 + Clade C).
- **`2_generate_mito_samplesheet.py`**: converts metadata into `PULGA`-ready `samples.tsv` tables (automatic `hifi`/`pacbio-raw`/`nano-hq`/`nano-raw` typing and batching).
- **`3_summarize_metadata_plots.py`**: 6-panel 300 DPI metadata dashboard and taxonomic bias report.
- **`analyze_mito_cohort.py` & `plot_mito_cohort.py`**: aggregate final metrics across multiple `PULGA` runs (lengths, depth, PCGs, topology, **BUSCOrg**, RefSeq distances) and produce cohort plots.
- **`render_pipeline_flowchart.py`**: renders 300 DPI architecture diagrams (ES/EN).
