# Inputs and Sample Sheet (`config/samples.tsv`)

[← Back to Home](Home) · [Versión en Español](ES-Entradas-y-Tabla-de-Muestras)

---

## 1. `config/samples.tsv` Schema

The primary input to `PULGA` is a tab-separated (`TSV`) file.
- Empty lines and `#`-commented lines are automatically ignored.
- Empty cells and tokens `-`, `NA`, `NaN`, `none`, `null` are normalized as missing.
- Before any download or assembly begins, `VALIDATE_INPUTS` verifies table syntax, unique sample IDs, `Metazoa_RefSeq235` integrity, and database availability.

| Column | Required | Description |
| :--- | :---: | :--- |
| `especie` | Yes | Scientific name (spaces are converted to `_` in `sample_id`). |
| `clado` | Yes | Taxonomic clade (`1`–`5`, `clado_1`–`clado_5`, `C`, or `clado_C`). Determines output subfolder and fallback reference. |
| `proyectoSRA` | Conditional | SRA/ENA accession (`SRR...`/`ERR...`/`DRR...`). Required when no local `fastq` is provided. |
| `base_datos_proteica` | No | Path to `.dmnd` database. If omitted, resolves in cascade: 1) `resources/databases/clado_X_pcgs.dmnd` (Clade 2 falls back to pan-Nematoda), 2) `nematoda_all_clades_pcgs.dmnd`, 3) `params.protein_db`. |
| `fastq` | Conditional | Path to local FASTQ/FASTQ.GZ file. If present and >100 bytes, skips remote download (atomic reuse). |
| `Pacbio_ONT` | No | Sequencing platform: `ONT` (default) or `PACBIO`. |
| `tipo_dato` | No | Read subtype (`hifi`, `pacbio-raw`, `nano-hq`, `nano-raw`) used to select the Autocycler suite and `minimap2`/`Flye` presets. |
| `hospedador` | No | Host species for **optional diagnostic mapping** of filtered mitochondrial reads against the host mitogenome (`host_mapping/`). Does not perform nuclear read subtraction prior to assembly. |
| `referencia` | No | Explicit NCBI accession (e.g. `NC_001328.1`). If omitted, searches NCBI by species name or falls back to the clade reference. |
| `genome_size` | No | Expected organellar genome size in bp (default `15000`). |

---

## 2. Clade Reference Mitogenomes (Automatic Fallback)

When `referencia` is omitted and no same-species mitogenome is found in NCBI, `PULGA` automatically selects the corresponding clade reference:

| Clade | Reference Species | NCBI Accession |
| :---: | :--- | :--- |
| **Clade 1** | *Trichinella spiralis* | `NC_002681.1` |
| **Clade 2** | *Romanomermis culicivorax* | `NC_008640.1` |
| **Clade 3** | *Ascaris suum* | `NC_001327.1` |
| **Clade 4** | *Bursaphelenchus xylophilus* | `NC_023208.1` |
| **Clade 5** | *Caenorhabditis elegans* | `NC_001328.1` |
| **Clade C** | *Plectus aquatilis* | `KX017524.1` |

---

## 3. Remote Downloads & Adaptive Partial Download (ENA / SRA)

By default, when `fastq` is empty and `proyectoSRA` contains a public accession, `PULGA` tries `DOWNLOAD_ENA` first (`maxForks = 2`, automatic retries) and falls back to `DOWNLOAD_SRA` (`fasterq-dump`).

### Opt-in Mode: Adaptive Partial Download (`--enable_partial_download true`)
For large WGS long-read runs (tens of GB), avoid downloading the entire archive by enabling progressive HTTP `Range` fetching:

```bash
nextflow run main.nf \
    --samples_table config/samples.tsv \
    --enable_partial_download true \
    --partial_download_steps "1,2,5,full" \
    --min_mito_depth 30
```

1. `bin/partial_fetch_and_validate.py` fetches progressive chunks via HTTP `Range` from ENA (`1 GB → 2 GB → 5 GB → full`).
2. Safely truncates on exact compressed FASTQ/FASTA record boundaries (`zlib`) and validates `gzip` integrity.
3. Estimates effective organellar depth using **DIAMOND v2.2.9**. Once depth exceeds `--min_mito_depth` (default `30×`), downloading stops immediately and assembly proceeds.
