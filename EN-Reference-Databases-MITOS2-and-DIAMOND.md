# Reference Databases (`Metazoa_RefSeq235` + Clade DIAMOND DBs)

[← Back to Home](Home) · [Versión en Español](ES-Bases-de-Datos-MITOS2-y-DIAMOND)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25141159.svg)](https://doi.org/10.5281/zenodo.25141159)

This page documents how the custom **`Metazoa_RefSeq235`** database for MITOS2 was built, how the **clade-specific Nematoda DIAMOND protein databases** were compiled, how to verify and install them from Zenodo, and how to expand them incrementally using **DIAMOND `v2.2.9 --append`**.

> **Official Zenodo Distribution**:
> - **Concept DOI (always points to latest version)**: [`10.5281/zenodo.25141159`](https://doi.org/10.5281/zenodo.25141159)
> - **Version DOI (`v1.0.0`)**: [`10.5281/zenodo.25141160`](https://zenodo.org/records/25141160)
> - **Author**: Agustín Baricalla (CONICET, ORCID: [`0000-0002-7246-2998`](https://orcid.org/0000-0002-7246-2998))

---

## 1. MITOS2 Database: `Metazoa_RefSeq235`

### 1.1. Motivation
The legacy MITOS2 database (`refseq81m`, Zenodo `record/4284483`) is based on **NCBI RefSeq Release 81 (~2017)** and has limited representation for divergent metazoan lineages—particularly non-model nematodes (Clades 1, 2, 4, and Clade C)—causing incomplete annotations or shifted boundaries in coding genes such as `atp8`, `nad2`, `nad4l`, and `nad6`.

**`Metazoa_RefSeq235`** updates the entire MITOS2 protein repertoire to **NCBI RefSeq Release 235 (Metazoa, >15,700 mitogenomes)** while preserving the RNA covariance models (`Infernal` `.cm`) and internal statistical matrices required by MITOS2 `v2.1.10`.

### 1.2. Verified Inventory (`170.30 MB`, 210 files)

| Component | Files | Uncompressed Size | Description |
| :--- | :---: | :---: | :--- |
| `featureProt/` | 180 | 143.75 MB | Protein FASTA (`.fas`) for all 22 MITOS2-supported protein features from **NCBI RefSeq 235** + BLAST+ indices (`makeblastdb -dbtype prot`) |
| `auxinfo.json` | 1 | 17.01 MB | Rebuilt JSON metadata via `bin/build_mitos2_auxinfo.py`: inherits `inner`, `len_pval`, `start`, `stop`, and `OH`/`OL` lengths from `refseq81m`, and recomputes `fas2len` ($\text{aa} \times 3$) on RefSeq 235 |
| `featureNuc/` | 4 | 6.96 MB | Nucleotide sequences and BLAST indices for replication origins (`OH`: 5,209 entries; `OL`: 1,208 entries) |
| `ncRNA/` | 25 | 2.58 MB | Infernal covariance models (`.cm`) for 22 tRNAs, `rrnS` (12S), `rrnL` (16S), and `OL` inherited from `refseq81m` |
| **Total** | **210** | **170.30 MB** | Packaged in `Metazoa_RefSeq235.tar.gz` (**38 MB**) |

### 1.3. Reproducible Build Procedure
1. Copy `ncRNA/` and `featureNuc/` from `refseq81m` (Zenodo `record/4284483`) into `Metazoa_RefSeq235/`.
2. Populate `featureProt/` with the 22 protein feature `.fas` files from **NCBI RefSeq 235** and index each with BLAST+:
   ```bash
   for fas in Metazoa_RefSeq235/featureProt/*.fas; do
       singularity exec -B . resources/singularity/mitos.sif makeblastdb -in "$fas" -dbtype prot
   done
   ```
3. Rebuild `auxinfo.json`:
   ```bash
   python3 bin/build_mitos2_auxinfo.py \
       resources/mitos_db/refseq81m/auxinfo.json \
       resources/mitos_db/Metazoa_RefSeq235/featureProt \
       resources/mitos_db/Metazoa_RefSeq235/featureNuc \
       resources/mitos_db/Metazoa_RefSeq235/auxinfo.json
   ```

---

## 2. Clade-Specific DIAMOND Databases (`nematoda_clade_diamond_dbs.tar.gz`)

- **Zenodo `v1.0.0` compilation**: DIAMOND `v2.1.25` (binary format `v3`, **100% forward-compatible with DIAMOND `v2.2.9`**).
- **Total in `nematoda_all_clades_pcgs.dmnd`**: `5,539` protein sequences (`1,572,019` amino acids).
- **Inventory (`2.3 MB` compressed)**:
  - `clado_1_pcgs.{dmnd,faa}` — Clade 1 (*Dorylaimia*)
  - `clado_3_pcgs.{dmnd,faa}` — Clade 3 (*Spirurina*)
  - `clado_4_pcgs.{dmnd,faa}` — Clade 4 (*Tylenchina*)
  - `clado_5_pcgs.{dmnd,faa}` — Clade 5 (*Rhabditina*)
  - `clado_C_pcgs.{dmnd,faa}` — Clade C (basal *Chromadorea*)
  - `nematoda_all_clades_pcgs.{dmnd,faa}` — Pan-Nematoda DB (automatic fallback for Clade 2)
  - `nematoda_pcg_presence_absence_table.{tsv,csv}` and `nematoda_pcg_presence_absence_summary.md`

To rebuild `.dmnd` indices from the bundled `.faa` files:
```bash
for faa in resources/databases/*_pcgs.faa; do
    diamond makedb --in "$faa" -d "${faa%.faa}"
done
```

---

## 3. `SHA-256` Checksums & Installation

| File | Size | SHA-256 |
| :--- | :---: | :--- |
| `Metazoa_RefSeq235.tar.gz` | 38 MB | `d8100b8493bb76cfad5ba718906f8ce445e5034a58a5f2bc71d7f6b8aaead725` |
| `nematoda_clade_diamond_dbs.tar.gz` | 2.3 MB | `f4c2bdc7ff3494d3df03b626445f4923f395460b7d587fd8800148fe145e4649` |

```bash
# Automatic installation (SIFs + Metazoa_RefSeq235 + DIAMOND DBs with SHA-256 verification)
bash bin/download_sifs.sh
```

```bash
# Manual download from Zenodo (v1.0.0 — 10.5281/zenodo.25141160)
UA="PULGA/1.2.0 (https://github.com/aabaricalla/PULGA)"
curl -L -f -A "$UA" -o Metazoa_RefSeq235.tar.gz "https://zenodo.org/api/records/25141160/files/Metazoa_RefSeq235.tar.gz/content"
curl -L -f -A "$UA" -o nematoda_clade_diamond_dbs.tar.gz "https://zenodo.org/api/records/25141160/files/nematoda_clade_diamond_dbs.tar.gz/content"
curl -L -f -A "$UA" -o SHA256SUMS.txt "https://zenodo.org/api/records/25141160/files/SHA256SUMS.txt/content"
sha256sum -c SHA256SUMS.txt
mkdir -p resources/mitos_db resources/databases
tar -xzf Metazoa_RefSeq235.tar.gz -C resources/mitos_db/
tar -xzf nematoda_clade_diamond_dbs.tar.gz -C resources/databases/
```

---

## 4. Incremental Updates (`DIAMOND v2.2.9 --append`)

Starting in **`PULGA v1.2.0`**, `diamond.sif` ships with **DIAMOND `v2.2.9`** (`quay.io/biocontainers/diamond:2.2.9--he361c42_0`), enabling native **`diamond makedb --append`**. Newly assembled proteins certified as `Complete` by **BUSCOrg** (*BUSCO Organelles*, `S`/`D` status, zero internal stops, dual `DIAMOND+HMM` evidence, and `SHA-256` deduplication) can be appended directly to `<clade>_pcgs.dmnd` and `nematoda_all_clades_pcgs.dmnd` without rebuilding from scratch:

```bash
python3 bin/update_diamond_db.py \
    --buscorg-tsv results/<clade>/<sample>/buscorg/<sample>_buscorg_per_gene.tsv \
    --peptides results/<clade>/<sample>/rotated/<sample>_peptides.fasta \
    --sample-id <sample> --species <Species_name> --clade <clade>
```

Every appended sequence is audited with its `SHA-256` hash, species, and DIAMOND version in `resources/databases/diamond_append_registry.tsv` (with atomic `.bak` rollback).
