# Bases de Datos de Referencia (`Metazoa_RefSeq235` + DIAMOND por Clado)

[← Volver al inicio](Home) · [English version](EN-Reference-Databases-MITOS2-and-DIAMOND)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25141159.svg)](https://doi.org/10.5281/zenodo.25141159)

Este documento describe cómo se construyó la base de datos personalizada **`Metazoa_RefSeq235`** para MITOS2, cómo se compilaron las **bases proteicas DIAMOND por clado de Nematoda**, cómo verificarlas e instalarlas desde Zenodo y cómo expandirlas incrementalmente con **DIAMOND `v2.2.9 --append`**.

> **Distribución oficial en Zenodo**:
> - **Concept DOI (última versión)**: [`10.5281/zenodo.25141159`](https://doi.org/10.5281/zenodo.25141159)
> - **Version DOI (`v1.0.0`)**: [`10.5281/zenodo.25141160`](https://zenodo.org/records/25141160)
> - **Autor**: Agustín Baricalla (CONICET, ORCID: [`0000-0002-7246-2998`](https://orcid.org/0000-0002-7246-2998))

---

## 1. Base de Datos MITOS2: `Metazoa_RefSeq235`

### 1.1. Motivación
La base estándar histórica de MITOS2 (`refseq81m`, Zenodo `record/4284483`) proviene de **NCBI RefSeq Release 81 (~2017)** y presenta cobertura limitada en linajes divergentes de metazoos —en particular nematodos no modelo (Clados 1, 2, 4 y Clado C)—, ocasionando anotaciones incompletas o desplazamientos en genes como `atp8`, `nad2`, `nad4l` o `nad6`.

**`Metazoa_RefSeq235`** actualiza todo el repertorio proteico de MITOS2 a **NCBI RefSeq Release 235 (Metazoa, >15,700 mitogenomas)** preservando intactos los modelos de covarianza de ARN (`Infernal` `.cm`) y matrices estadísticas internas de MITOS2 `v2.1.10`.

### 1.2. Estructura e Inventario Verificado (`170.30 MB`, 210 archivos)

| Componente | Archivos | Tamaño sin comprimir | Descripción |
| :--- | :---: | :---: | :--- |
| `featureProt/` | 180 | 143.75 MB | Secuencias proteicas FASTA (`.fas`) de los 22 features proteicos soportados por MITOS2 desde **NCBI RefSeq 235** + índices BLAST+ (`makeblastdb -dbtype prot`) |
| `auxinfo.json` | 1 | 17.01 MB | Metadatos JSON reconstruidos con `bin/build_mitos2_auxinfo.py`: hereda `inner`, `len_pval`, `start`, `stop` y longitudes `OH`/`OL` de `refseq81m`, y recalcula `fas2len` ($\text{aa} \times 3$) sobre RefSeq 235 |
| `featureNuc/` | 4 | 6.96 MB | Secuencias e índices BLAST nucleotídicos para orígenes de replicación (`OH`: 5,209 entradas; `OL`: 1,208 entradas) |
| `ncRNA/` | 25 | 2.58 MB | Modelos de covarianza Infernal (`.cm`) para 22 tRNAs, `rrnS` (12S), `rrnL` (16S) y `OL` heredados de `refseq81m` |
| **Total** | **210** | **170.30 MB** | Empaquetado en `Metazoa_RefSeq235.tar.gz` (**38 MB**) |

### 1.3. Procedimiento Reproducible de Construcción
1. Copiar `ncRNA/` y `featureNuc/` desde `refseq81m` (Zenodo `record/4284483`) hacia `Metazoa_RefSeq235/`.
2. Incorporar los `.fas` de los 22 features proteicos de **NCBI RefSeq 235** en `featureProt/` e indexar cada archivo con BLAST+:
   ```bash
   for fas in Metazoa_RefSeq235/featureProt/*.fas; do
       singularity exec -B . resources/singularity/mitos.sif makeblastdb -in "$fas" -dbtype prot
   done
   ```
3. Reconstruir `auxinfo.json`:
   ```bash
   python3 bin/build_mitos2_auxinfo.py \
       resources/mitos_db/refseq81m/auxinfo.json \
       resources/mitos_db/Metazoa_RefSeq235/featureProt \
       resources/mitos_db/Metazoa_RefSeq235/featureNuc \
       resources/mitos_db/Metazoa_RefSeq235/auxinfo.json
   ```

---

## 2. Bases DIAMOND por Clado (`nematoda_clade_diamond_dbs.tar.gz`)

- **Compilación base en Zenodo `v1.0.0`**: DIAMOND `v2.1.25` (formato binario `v3`, **100% compatible hacia adelante con DIAMOND `v2.2.9`**).
- **Total en `nematoda_all_clades_pcgs.dmnd`**: `5,539` secuencias proteicas (`1,572,019` aminoácidos).
- **Inventario (`2.3 MB` comprimido)**:
  - `clado_1_pcgs.{dmnd,faa}` — Clado 1 (*Dorylaimia*)
  - `clado_3_pcgs.{dmnd,faa}` — Clado 3 (*Spirurina*)
  - `clado_4_pcgs.{dmnd,faa}` — Clado 4 (*Tylenchina*)
  - `clado_5_pcgs.{dmnd,faa}` — Clado 5 (*Rhabditina*)
  - `clado_C_pcgs.{dmnd,faa}` — Clado C (*Chromadorea* basales)
  - `nematoda_all_clades_pcgs.{dmnd,faa}` — Base pan-Nematoda (fallback automático para Clado 2)
  - `nematoda_pcg_presence_absence_table.{tsv,csv}` y `nematoda_pcg_presence_absence_summary.md`

Si necesitas regenerar los `.dmnd` desde los `.faa` incluidos:
```bash
for faa in resources/databases/*_pcgs.faa; do
    diamond makedb --in "$faa" -d "${faa%.faa}"
done
```

---

## 3. Verificación `SHA-256` e Instalación

| Archivo | Tamaño | SHA-256 |
| :--- | :---: | :--- |
| `Metazoa_RefSeq235.tar.gz` | 38 MB | `d8100b8493bb76cfad5ba718906f8ce445e5034a58a5f2bc71d7f6b8aaead725` |
| `nematoda_clade_diamond_dbs.tar.gz` | 2.3 MB | `f4c2bdc7ff3494d3df03b626445f4923f395460b7d587fd8800148fe145e4649` |

```bash
# Instalación automática (SIFs + Metazoa_RefSeq235 + DIAMOND con validación SHA-256)
bash bin/download_sifs.sh
```

```bash
# Descarga manual desde Zenodo (v1.0.0 — 10.5281/zenodo.25141160)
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

## 4. Actualización Incremental (`DIAMOND v2.2.9 --append`)

A partir de **`PULGA v1.2.0`**, `diamond.sif` utiliza **DIAMOND `v2.2.9`** (`quay.io/biocontainers/diamond:2.2.9--he361c42_0`), que habilita **`diamond makedb --append`**. Esto permite incorporar proteínas recién ensambladas y certificadas como `Complete` por **BUSCOrg** (*BUSCO Organelas*, estados `S`/`D`, cero codones stop internos, doble evidencia `DIAMOND+HMM` y deduplicación `SHA-256`) tanto a `<clado>_pcgs.dmnd` como a `nematoda_all_clades_pcgs.dmnd` sin reconstruir las bases desde cero:

```bash
python3 bin/update_diamond_db.py \
    --buscorg-tsv results/<clado>/<sample>/buscorg/<sample>_buscorg_per_gene.tsv \
    --peptides results/<clado>/<sample>/rotated/<sample>_peptides.fasta \
    --sample-id <sample> --species <Species_name> --clade <clado>
```

Cada secuencia incorporada queda auditada con su hash `SHA-256`, especie y versión de DIAMOND en `resources/databases/diamond_append_registry.tsv` (con respaldo atómico `.bak`).
