# Licencias, Créditos y Publicaciones (`PULGA v1.2.0`)

[← Volver al inicio](Home) · [English version](EN-Licenses-and-Citations)

---

## 1. Licencia y Cita Principal de `PULGA`

- **Licencia de `PULGA`**: **MIT License** ([`LICENSE`](https://github.com/aabaricalla/PULGA/blob/main/LICENSE)) — uso libre, modificación y redistribución académica y comercial con atribución.
- **Artículo base**:
  > Macchiaroli, N., Baricalla, A. A., Fernandez-Shanahan, T., Ingravidi, M. L., Sananez, I., Arce, L. F., Franchini, G., & Kamenetzky, L. (2026). *Genome skimming reveals a multipartite mitochondrial genome in the parasitic nematode Dioctophyme renale*. **BMC Genomics**. DOI: [`10.1186/s12864-026-13332-3`](https://doi.org/10.1186/s12864-026-13332-3).
- **Bases de datos de referencia (`Metazoa_RefSeq235` + DIAMOND por clado)**:
  > Baricalla, A. A. (2026). *PULGA Reference Databases (`Metazoa_RefSeq235` + Nematoda Clade DIAMOND DBs)*. **Zenodo**. Concept DOI: [`10.5281/zenodo.25141159`](https://doi.org/10.5281/zenodo.25141159).

---

## 2. Matriz Consolidada de Herramientas y Licencias

Todas las herramientas de terceros son invocadas por `PULGA` como **procesos externos aislados dentro de contenedores** (Singularity/Apptainer o Docker), por lo que no hay conflicto de licencias con la licencia MIT del pipeline.

| Herramienta / Componente | Rol en `PULGA` | Licencia | Uso Académico | Uso Comercial | Repositorio Oficial |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Nextflow** | Orquestación DSL2 | Apache-2.0 | Sí | Sí | [nextflow-io/nextflow](https://github.com/nextflow-io/nextflow) |
| **Singularity / Apptainer** | Contenedores HPC | BSD-3-Clause | Sí | Sí | [apptainer/apptainer](https://github.com/apptainer/apptainer) |
| **DIAMOND (`v2.2.9`)** | Captura organelar, filtrado, **BUSCOrg** y `--append` | GPL-3.0 | Sí | Sí | [bbuchfink/diamond](https://github.com/bbuchfink/diamond) |
| **Autocycler** | Ensamblaje consenso multi-ensamblador | GPL-3.0 | Sí | Sí | [rrwick/Autocycler](https://github.com/rrwick/Autocycler) |
| **Flye** | Ensamblaje *de novo* (directo o en Autocycler) | BSD-3-Clause | Sí | Sí | [mikolmogorov/Flye](https://github.com/mikolmogorov/Flye) |
| **Hifiasm** | Ensamblaje *de novo* (directo o en Autocycler) | MIT | Sí | Sí | [chhylp123/hifiasm](https://github.com/chhylp123/hifiasm) |
| **Miniasm / Raven / Myloasm / Redbean / metaMDBG / LJA / Ilesta** | Ensambladores internos/opcionales de Autocycler | MIT / BSD-3 | Sí | Sí | Ver sección 4 (repositorios individuales) |
| **Canu / NextDenovo / Plassembler** | Ensambladores opcionales en Autocycler | GPL-3.0 | Sí | Sí | Ver sección 4 (repositorios individuales) |
| **Minimap2** | Auto-alineamiento, mapeo y comparación con referencia | MIT | Sí | Sí | [lh3/minimap2](https://github.com/lh3/minimap2) |
| **Samtools / HTSlib** | BAM ordenado/indexado, profundidad y conteo | MIT / BSD | Sí | Sí | [samtools/samtools](https://github.com/samtools/samtools) |
| **Medaka** | Pulido neuronal opcional para ONT y `pysam` | **ONT Public License** | **Sí** | **Restringido** | [nanoporetech/medaka](https://github.com/nanoporetech/medaka) |
| **MITOS2 (`v2.1.10`)** | Anotación *de novo* multi-referencia (`Metazoa_RefSeq235`) | MIT | Sí | Sí | [Bernt/MITOS](https://gitlab.com/Bernt/MITOS) |
| **MitoFinder** | Anotación complementaria basada en referencia | MIT | Sí | Sí | [RemiAllio/MitoFinder](https://github.com/RemiAllio/MitoFinder) |
| **HMMER (`3.4`)** | Perfiles HMM de **BUSCOrg** (*BUSCO Organelas*) | BSD-3-Clause | Sí | Sí | [EddyRivasLab/hmmer](https://github.com/EddyRivasLab/hmmer) |
| **INFERNAL (`1.1.5`)** | Modelos `.cm` de rRNA/tRNA (MITOS2 y **BUSCOrg**) | BSD-3-Clause | Sí | Sí | [EddyRivasLab/infernal](https://github.com/EddyRivasLab/infernal) |
| **gbdraw** | Mapas circulares de publicación (PNG/SVG) | MIT | Sí | Sí | [satoshikawato/gbdraw](https://github.com/satoshikawato/gbdraw) |
| **Bandage** | Auditoría de grafos GFA | GPL-3.0+ | Sí | Sí | [rrwick/Bandage](https://github.com/rrwick/Bandage) |
| **MUMmer4 (`dnadiff`)** | Comparación de variantes SNPs/indels | Artistic-2.0 | Sí | Sí | [mummer4/mummer](https://github.com/mummer4/mummer) |
| **NucDiff** | Detección de variantes estructurales (SVs) | MPL-2.0 | Sí | Sí | [uio-cels/NucDiff](https://github.com/uio-cels/NucDiff) |
| **NanoPlot** | Control de calidad interactivo opcional | MIT | Sí | Sí | [wdecoster/NanoPlot](https://github.com/wdecoster/NanoPlot) |
| **enadownloader** | Descarga pública desde ENA | MIT | Sí | Sí | [sanger-pathogens/enadownloader](https://github.com/sanger-pathogens/enadownloader) |
| **NCBI SRA Toolkit** | Descarga pública fallback desde NCBI SRA | Public Domain | Sí | Sí | [ncbi/sra-tools](https://github.com/ncbi/sra-tools) |
| **SeqKit** *(opcional)* | Manipulación auxiliar de FASTQ/FASTA | MIT | Sí | Sí | [shenwei356/seqkit](https://github.com/shenwei356/seqkit) |
| **Python / NumPy / Matplotlib / Biopython** | Scripts analíticos, gráficos y manipulación GenBank | PSF / BSD / Biopython | Sí | Sí | [biopython/biopython](https://github.com/biopython/biopython) |
| **NCBI RefSeq 235 / GenBank** | Base de datos de referencia (`Metazoa_RefSeq235`) | Public Domain | Sí | Sí | [NCBI RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) |

---

## 3. Notas Legales y de Cumplimiento

- **Medaka (`Oxford Nanopore Technologies PLC. Public License`)**: es la única herramienta con licencia no-OSI. Su uso es **100% libre para fines de investigación académica** (*Research Purposes*, incluyendo investigación financiada por subsidios/grants públicos o privados), pero contiene restricciones para uso comercial o por competidores de ONT. En `PULGA` el pulido con Medaka es completamente opcional (`--polishing false`) y el contenedor oficial es descargado directamente por el usuario desde Oxford Nanopore.
- **Imágenes de contenedores y GPL-3.0**: todas las herramientas GPL-3.0 (`DIAMOND`, `Autocycler`, `Bandage`, `Canu`, `NextDenovo`, etc.) se ejecutan en contenedores independientes sin modificar ni enlazar su código fuente dentro de `PULGA`. Los repositorios fuente originales se acreditan en la tabla superior.
- **Bases de datos (`Metazoa_RefSeq235`)**: las secuencias de NCBI RefSeq son de dominio público; los modelos de covarianza de ARN (`ncRNA/*.cm`) heredados de `refseq81m` pertenecen a MITOS2 (Donath et al., 2019; Zenodo `10.5281/zenodo.4284483`).

---

## 4. Publicaciones Científicas a Citar por Etapa

Si utilizas `PULGA` en una publicación científica, te recomendamos citar el artículo base del flujo de trabajo junto con las herramientas clave ejecutadas en tu corrida:

### Orquestación y Contenedores
- **Nextflow**: Di Tommaso, P., Chatzou, M., Floden, E. W., Barja, P. P., Palumbo, E., & Notredame, C. (2017). Nextflow enables reproducible computational workflows. *Nature Biotechnology*, 35(4), 316–319. DOI: [`10.1038/nbt.3820`](https://doi.org/10.1038/nbt.3820)
- **Singularity**: Kurtzer, G. M., Sochat, V., & Bauer, M. W. (2017). Singularity: Scientific containers for mobility of compute. *PLoS ONE*, 12(5), e0177459. DOI: [`10.1371/journal.pone.0177459`](https://doi.org/10.1371/journal.pone.0177459)

### Ingesta, Control de Calidad y Captura por Homología
- **DIAMOND**: Buchfink, B., Reuter, K., & Drost, H.-G. (2021). Sensitive protein alignments at tree-of-life scale using DIAMOND. *Nature Methods*, 18(4), 366–368. DOI: [`10.1038/s41592-021-01101-x`](https://doi.org/10.1038/s41592-021-01101-x)
- **NanoPlot / NanoPack2**: De Coster, W., & Rademakers, R. (2023). NanoPack2: population-scale evaluation of long-read sequencing data. *Bioinformatics*, 39(5), btad311. DOI: [`10.1093/bioinformatics/btad311`](https://doi.org/10.1093/bioinformatics/btad311)
- **SeqKit**: Shen, W., Le, S., Li, Y., & Hu, F. (2016). SeqKit: A cross-platform and ultrafast toolkit for FASTA/Q file manipulation. *PLoS ONE*, 11(10), e0163962. DOI: [`10.1371/journal.pone.0163962`](https://doi.org/10.1371/journal.pone.0163962)

### Ensamblaje *De Novo*, Grafos y Mapeo
- **Autocycler**: Wick, R. R., Howden, B. P., & Stinear, T. P. (2025). Autocycler: long-read consensus assembly for bacterial genomes. *Bioinformatics*, btaf474. DOI: [`10.1093/bioinformatics/btaf474`](https://doi.org/10.1093/bioinformatics/btaf474)
- **Flye**: Kolmogorov, M., Yuan, J., Lin, Y., & Pevzner, P. A. (2019). Assembly of long, error-prone reads using repeat graphs. *Nature Biotechnology*, 37(5), 540–546. DOI: [`10.1038/s41587-019-0072-8`](https://doi.org/10.1038/s41587-019-0072-8)
- **Hifiasm**: Cheng, H., Concepcion, G. T., Feng, X., Zhang, H., & Li, H. (2021). Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm. *Nature Methods*, 18(2), 170–175. DOI: [`10.1038/s41592-020-01056-5`](https://doi.org/10.1038/s41592-020-01056-5)
- **Canu** *(ensamblador en Autocycler)*: Koren, S., Walenz, B. P., Berlin, K., Miller, J. R., Bergman, N. H., & Phillippy, A. M. (2017). Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation. *Genome Research*, 27(5), 722–736. DOI: [`10.1101/gr.215087.116`](https://doi.org/10.1101/gr.215087.116)
- **Miniasm** *(ensamblador en Autocycler)*: Li, H. (2016). Minimap and miniasm: fast mapping and de novo assembly for noisy long sequences. *Bioinformatics*, 32(14), 2103–2110. DOI: [`10.1093/bioinformatics/btw152`](https://doi.org/10.1093/bioinformatics/btw152)
- **Raven** *(ensamblador en Autocycler)*: Vaser, R., & Šikić, M. (2021). Time- and memory-efficient genome assembly with Raven. *Nature Computational Science*, 1(5), 332–336. DOI: [`10.1038/s43588-021-00073-4`](https://doi.org/10.1038/s43588-021-00073-4)
- **Redbean (`wtdbg2`)** *(ensamblador en Autocycler)*: Ruan, J., & Li, H. (2020). Fast and accurate long-read assembly with wtdbg2. *Nature Methods*, 17(2), 155–158. DOI: [`10.1038/s41592-019-0669-3`](https://doi.org/10.1038/s41592-019-0669-3)
- **Myloasm** *(ensamblador en Autocycler)*: Shaw, J., Marin, M. G., & Li, H. (2025). High-resolution metagenome assembly for modern long reads with myloasm. *bioRxiv*. DOI: [`10.1101/2025.09.05.674543`](https://doi.org/10.1101/2025.09.05.674543) · [bluenote-1577/myloasm](https://github.com/bluenote-1577/myloasm)
- **NextDenovo** *(ensamblador opcional en Autocycler)*: Hu, J., Wang, Z., Sun, Z., et al. (2024). NextDenovo: an efficient error correction and accurate assembly tool for noisy long reads. *Genome Biology*, 25, 107. DOI: [`10.1186/s13059-024-03252-4`](https://doi.org/10.1186/s13059-024-03252-4)
- **Plassembler** *(ensamblador opcional en Autocycler)*: Bouras, G., Sheppard, A. E., Mallawaarachchi, V., & Vreugde, S. (2023). Plassembler: an automated bacterial plasmid assembly tool. *Bioinformatics*, 39(7), btad409. DOI: [`10.1093/bioinformatics/btad409`](https://doi.org/10.1093/bioinformatics/btad409)
- **metaMDBG** *(ensamblador opcional en Autocycler)*: Benoit, G., Raguideau, S., James, R., Phillippy, A. M., Chikhi, R., & Quince, C. (2024). High-quality metagenome assembly from long accurate reads with metaMDBG. *Nature Biotechnology*, 42(9), 1378–1383. DOI: [`10.1038/s41587-023-01983-6`](https://doi.org/10.1038/s41587-023-01983-6)
- **LJA** *(ensamblador opcional en Autocycler)*: Bankevich, A., Bzikadze, A. V., Kolmogorov, M., Antipov, D., & Pevzner, P. A. (2022). Multiplex de Bruijn graphs enable genome assembly from long, high-fidelity reads. *Nature Biotechnology*, 40(7), 1075–1081. DOI: [`10.1038/s41587-022-01220-6`](https://doi.org/10.1038/s41587-022-01220-6)
- **Ilesta** *(ensamblador opcional en Autocycler)*: Vlaere, Y. *Ilesta: overlap-layout-consensus long-read genome assembler*. [https://github.com/yvlaere/Ilesta](https://github.com/yvlaere/Ilesta)
- **Bandage**: Wick, R. R., Schultz, M. B., Zobel, J., & Holt, K. E. (2015). Bandage: interactive visualization of de novo genome assemblies. *Bioinformatics*, 31(20), 3350–3352. DOI: [`10.1093/bioinformatics/btv383`](https://doi.org/10.1093/bioinformatics/btv383)
- **Minimap2**: Li, H. (2018). Minimap2: pairwise alignment for nucleotide sequences. *Bioinformatics*, 34(18), 3094–3100. DOI: [`10.1093/bioinformatics/bty191`](https://doi.org/10.1093/bioinformatics/bty191)
- **Samtools**: Danecek, P., Bonfield, J. K., Liddle, J., Marshall, J., Ohan, V., Pollard, M. O., Whitwham, A., Keane, T., McCarthy, S. A., Davies, R. M., & Li, H. (2021). Twelve years of SAMtools and BCFtools. *GigaScience*, 10(2), giab008. DOI: [`10.1093/gigascience/giab008`](https://doi.org/10.1093/gigascience/giab008)
- **Medaka**: Oxford Nanopore Technologies. *medaka: Sequence correction provided by ONT Research*. [https://github.com/nanoporetech/medaka](https://github.com/nanoporetech/medaka)

### Anotación Funcional, **BUSCOrg** (*BUSCO Organelas*) y Bases de Datos
- **MITOS2**: Donath, A., Jühling, F., Al-Arab, M., Bernhart, S. H., Reinhardt, F., Stadler, P. F., Middendorf, M., & Bernt, M. (2019). Improved annotation of protein-coding genes boundaries in metazoan mitochondrial genomes. *Nucleic Acids Research*, 47(20), 10543–10552. DOI: [`10.1093/nar/gkz833`](https://doi.org/10.1093/nar/gkz833)
- **MitoFinder**: Allio, R., Schomaker-Bastos, A., Romiguier, J., Prosdocimi, F., Nabholz, B., & Delsuc, F. (2020). MitoFinder: Efficient automated large-scale extraction of mitogenomic data in target enrichment phylogenomics. *Molecular Ecology Resources*, 20(4), 892–905. DOI: [`10.1111/1755-0998.13160`](https://doi.org/10.1111/1755-0998.13160)
- **HMMER**: Eddy, S. R. (2011). Accelerated Profile HMM Searches. *PLoS Computational Biology*, 7(10), e1002195. DOI: [`10.1371/journal.pcbi.1002195`](https://doi.org/10.1371/journal.pcbi.1002195)
- **INFERNAL**: Nawrocki, E. P., & Eddy, S. R. (2013). Infernal 1.1: 100-fold faster RNA homology searches. *Bioinformatics*, 29(22), 2933–2935. DOI: [`10.1093/bioinformatics/btt509`](https://doi.org/10.1093/bioinformatics/btt509)
- **NCBI RefSeq**: O'Leary, N. A., Wright, M. W., Brister, J. R., et al. (2016). Reference sequence (RefSeq) database at NCBI: current status, taxonomic expansion, and functional annotation. *Nucleic Acids Research*, 44(D1), D733–D745. DOI: [`10.1093/nar/gkv1189`](https://doi.org/10.1093/nar/gkv1189)
- **Biopython**: Cock, P. J. A., Antao, T., Chang, J. T., et al. (2009). Biopython: freely available Python tools for computational molecular biology and bioinformatics. *Bioinformatics*, 25(11), 1422–1423. DOI: [`10.1093/bioinformatics/btp163`](https://doi.org/10.1093/bioinformatics/btp163)

### Visualización y Genómica Comparada
- **gbdraw**: Kawato, S. (2026). *gbdraw: Circular and linear visualization of annotated GenBank files*. *bioRxiv*. DOI: [`10.64898/2026.04.07.716863`](https://doi.org/10.64898/2026.04.07.716863)
- **MUMmer4**: Marçais, G., Delcher, A. L., Phillippy, A. M., Coston, R., Salzberg, S. L., & Zimin, A. (2018). MUMmer4: A fast and versatile genome alignment system. *PLoS Computational Biology*, 14(1), e1005944. DOI: [`10.1371/journal.pcbi.1005944`](https://doi.org/10.1371/journal.pcbi.1005944)
- **NucDiff**: Khelik, K., Lagesen, K., Sandve, G. K., Rognes, T., & Nederbragt, A. J. (2017). NucDiff: in-depth characterization and annotation of differences between two sets of DNA sequences. *BMC Bioinformatics*, 18, 338. DOI: [`10.1186/s12859-017-1748-z`](https://doi.org/10.1186/s12859-017-1748-z)

---

## 5. BibTeX de Referencia Principal

```bibtex
@article{macchiaroli2026dioctophyme,
  title   = {Genome skimming reveals a multipartite mitochondrial genome in the parasitic nematode Dioctophyme renale},
  author  = {Macchiaroli, Natalia and Baricalla, Agustin A. and Fernandez-Shanahan, Tomas and Ingravidi, Maria L. and Sananez, Ines and Arce, Lucas F. and Franchini, Gisela and Kamenetzky, Laura},
  journal = {BMC Genomics},
  year    = {2026},
  doi     = {10.1186/s12864-026-13332-3}
}

@dataset{baricalla2026pulga_db,
  author    = {Baricalla, Agustin A.},
  title     = {PULGA Reference Databases (Metazoa\_RefSeq235 and Nematoda Clade DIAMOND Databases)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25141159}
}
```
