# PULGA Wiki (`v1.2.0`)

<p align="center">
  <img alt="PULGA — Protein-guided Unreferenced Long-read Genome Assembler" src="https://raw.githubusercontent.com/aabaricalla/PULGA/main/docs/images/logo/pulga_horizontal_light.svg" width="540">
</p>

> **Laboratorio de Genómica y Bioinformática de Patógenos** · Instituto de Biociencias, Biotecnología y Biología Traslacional (**iB3**), Facultad de Ciencias Exactas y Naturales, Universidad de Buenos Aires (**FCEN-UBA**) / **CONICET**.

Bienvenido a la documentación oficial de **`PULGA`** (*Protein-guided Unreferenced Long-read Genome Assembler*, anteriormente `mito_nextflow`). Utiliza el menú lateral o los enlaces directos a continuación en tu idioma preferido.

---

## Documentación en Español

| Sección | Contenido |
| :--- | :--- |
| [Instalación y Contenedores](ES-Instalacion-y-Contenedores) | Requisitos (Nextflow, Singularity/Apptainer/Docker), descarga automática y tabla de contenedores SIF |
| [Entradas y Tabla de Muestras](ES-Entradas-y-Tabla-de-Muestras) | Esquema de `config/samples.tsv`, referencias por clado y descarga parcial adaptativa ENA/SRA |
| [Parámetros y Perfiles](ES-Parametros-y-Perfiles) | Referencia completa de `nextflow.config`, perfiles HPC (`slurm`/`lsf`/`docker`) y suites de Autocycler |
| [Salidas y Entregables](ES-Salidas-y-Entregables) | Árbol de resultados `results/<clado>/<sample_id>/`, mapas `gbdraw`, **BUSCOrg** (*BUSCO Organelas*) y reportes |
| [Flujo Técnico y Metodología](ES-Flujo-Tecnico-y-Metodologia) | Arquitectura completa (`WORKFLOW`), vistas `nf-metro`, matriz de procesos, curación BAM, anotación dual y **BUSCOrg** |
| [Bases de Datos (MITOS2 y DIAMOND)](ES-Bases-de-Datos-MITOS2-y-DIAMOND) | Construcción y checksums de `Metazoa_RefSeq235` (Zenodo) + actualización incremental con **DIAMOND v2.2.9 `--append`** |
| [Desarrollo, Scripts y Tests](ES-Desarrollo-Scripts-y-Tests) | Utilidades offline en `bin/`, suite de minería/cohorte en `scripts/` y pruebas unitarias (`unittest`) |
| [Licencias y Publicaciones](ES-Licencias-y-Publicaciones) | Registro completo de licencias de software, notas legales (Medaka/GPL) y publicaciones científicas con DOIs |

---

## Documentation in English

| Section | Contents |
| :--- | :--- |
| [Installation and Containers](EN-Installation-and-Containers) | Requirements (Nextflow, Singularity/Apptainer/Docker), automated downloads, and full SIF container inventory |
| [Inputs and Sample Sheet](EN-Inputs-and-Sample-Sheet) | `config/samples.tsv` schema, clade fallback references, and adaptive partial ENA/SRA downloads |
| [Parameters and Execution Profiles](EN-Parameters-and-Execution-Profiles) | Full `nextflow.config` reference, execution profiles (`slurm`/`lsf`/`docker`), and Autocycler assembler suites |
| [Outputs and Deliverables](EN-Outputs-and-Deliverables) | Per-sample `results/<clade>/<sample_id>/` layout, `gbdraw` plots, **BUSCOrg** (*BUSCO Organelles*), and reports |
| [Workflow and Methodology](EN-Workflow-and-Methodology) | Complete architecture (`WORKFLOW`), `nf-metro` stage maps, process matrix, BAM curation, dual annotation, and **BUSCOrg** |
| [Reference Databases (MITOS2 and DIAMOND)](EN-Reference-Databases-MITOS2-and-DIAMOND) | `Metazoa_RefSeq235` construction & Zenodo checksums + incremental **DIAMOND v2.2.9 `--append`** updates |
| [Development, Scripts and Tests](EN-Development-Scripts-and-Tests) | Offline utilities in `bin/`, mining & cohort suite in `scripts/`, and automated unit tests (`unittest`) |
| [Licenses and Citations](EN-Licenses-and-Citations) | Complete software license matrix, legal notes (Medaka/GPL), and verified scientific citations with DOIs |
