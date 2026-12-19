# Entradas y Tabla de Muestras (`config/samples.tsv`)

[← Volver al inicio](Home) · [English version](EN-Inputs-and-Sample-Sheet)

---

## 1. Formato de `config/samples.tsv`

La entrada principal de `PULGA` es un archivo separado por tabuladores (`TSV`).
- Las líneas vacías o que comienzan con `#` se ignoran automáticamente.
- Los valores vacíos o tokens `-`, `NA`, `NaN`, `none`, `null` se normalizan como ausentes.
- Antes de ejecutar cualquier descarga o ensamblaje, el proceso `VALIDATE_INPUTS` verifica la integridad de la tabla, IDs únicos, presencia de `Metazoa_RefSeq235` y disponibilidad de bases de datos.

| Columna | Obligatoria | Descripción |
| :--- | :---: | :--- |
| `especie` | Sí | Nombre científico (los espacios se convierten a `_` en `sample_id`). |
| `clado` | Sí | Clado taxonómico (`1`–`5`, `clado_1`–`clado_5`, `C` o `clado_C`). Define la subcarpeta de salida y la referencia fallback. |
| `proyectoSRA` | Condicional | Accesión SRA/ENA (`SRR...`/`ERR...`/`DRR...`). Requerida si no se provee `fastq` local. |
| `base_datos_proteica` | No | Ruta al archivo `.dmnd`. Si se omite, resuelve en cascada: 1) `resources/databases/clado_X_pcgs.dmnd` (Clado 2 usa pan-Nematoda), 2) `nematoda_all_clades_pcgs.dmnd`, 3) `params.protein_db`. |
| `fastq` | Condicional | Ruta a archivo FASTQ/FASTQ.GZ local. Si existe y supera los 100 bytes, omite la descarga remota (reuso atómico). |
| `Pacbio_ONT` | No | Plataforma de secuenciación: `ONT` (por defecto) o `PACBIO`. |
| `tipo_dato` | No | Subtipo de lectura (`hifi`, `pacbio-raw`, `nano-hq`, `nano-raw`) para elegir automáticamente la suite de Autocycler y los presets de `minimap2`/`Flye`. |
| `hospedador` | No | Especie hospedadora para **mapeo diagnóstico opcional** de lecturas mitocondriales filtradas contra el mitogenoma del hospedador (`host_mapping/`). No realiza sustracción nuclear previa al ensamblaje. |
| `referencia` | No | Accesión NCBI explícita (ej. `NC_001328.1`). Si se omite, se busca la especie en NCBI o se utiliza la referencia automática del clado. |
| `genome_size` | No | Tamaño esperado del genoma organelar en bp (por defecto `15000`). |

---

## 2. Referencias Mitocondriales por Clado (Fallback Automático)

Cuando no se especifica `referencia` ni existe un mitogenoma de la misma especie en NCBI, `PULGA` selecciona automáticamente la referencia del clado correspondiente:

| Clado | Especie de Referencia | Accesión NCBI |
| :---: | :--- | :--- |
| **Clado 1** | *Trichinella spiralis* | `NC_002681.1` |
| **Clado 2** | *Romanomermis culicivorax* | `NC_008640.1` |
| **Clado 3** | *Ascaris suum* | `NC_001327.1` |
| **Clado 4** | *Bursaphelenchus xylophilus* | `NC_023208.1` |
| **Clado 5** | *Caenorhabditis elegans* | `NC_001328.1` |
| **Clado C** | *Plectus aquatilis* | `KX017524.1` |

---

## 3. Descarga Remota y Descarga Parcial Adaptativa (ENA / SRA)

Por defecto, si `fastq` está vacío y `proyectoSRA` contiene una accesión pública, `PULGA` intenta primero `DOWNLOAD_ENA` (con `maxForks = 2` y reintentos automáticos) y cae a `DOWNLOAD_SRA` (`fasterq-dump`) si ENA no responde.

### Modo Opt-in: Descarga Parcial Adaptativa (`--enable_partial_download true`)
Para corridas WGS pesadas (decenas de GB), puedes evitar descargar el dataset completo activando:

```bash
nextflow run main.nf \
    --samples_table config/samples.tsv \
    --enable_partial_download true \
    --partial_download_steps "1,2,5,full" \
    --min_mito_depth 30
```

1. `bin/partial_fetch_and_validate.py` descarga porciones progresivas vía HTTP `Range` directamente desde ENA (`1 GB → 2 GB → 5 GB → full`).
2. Trunca de forma segura en límites exactos de registros FASTQ/FASTA comprimidos (`zlib`) y valida la integridad `gzip`.
3. Estima la profundidad mitocondrial efectiva con **DIAMOND v2.2.9**. En cuanto supera `--min_mito_depth` (por defecto `30×`), detiene la descarga y continúa directamente al ensamblaje.
