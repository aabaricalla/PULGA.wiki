# Licenses, Credits and Citations (`PULGA v1.2.0`)

[← Back to Home](Home) · [Versión en Español](ES-Licencias-y-Publicaciones)

---

## 1. `PULGA` License & Primary Citation

- **`PULGA` License**: **MIT License** ([`LICENSE`](https://github.com/aabaricalla/PULGA/blob/main/LICENSE)) — free academic and commercial use, modification, and redistribution with attribution.
- **Foundational paper**:
  > Macchiaroli, N., Baricalla, A. A., Fernandez-Shanahan, T., Ingravidi, M. L., Sananez, I., Arce, L. F., Franchini, G., & Kamenetzky, L. (2026). *Genome skimming reveals a multipartite mitochondrial genome in the parasitic nematode Dioctophyme renale*. **BMC Genomics**. DOI: [`10.1186/s12864-026-13332-3`](https://doi.org/10.1186/s12864-026-13332-3).
- **Reference databases (`Metazoa_RefSeq235` + clade DIAMOND DBs)**:
  > Baricalla, A. A. (2026). *PULGA Reference Databases (`Metazoa_RefSeq235` + Nematoda Clade DIAMOND DBs)*. **Zenodo**. Concept DOI: [`10.5281/zenodo.25141159`](https://doi.org/10.5281/zenodo.25141159).

---

## 2. Consolidated Tool & License Matrix

All third-party tools are invoked by `PULGA` as **isolated external processes inside containers** (Singularity/Apptainer or Docker), ensuring full compatibility with `PULGA`'s MIT license.

| Tool / Component | Role in `PULGA` | License | Academic Use | Commercial Use | Official Repository |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Nextflow** | DSL2 orchestration | Apache-2.0 | Yes | Yes | [nextflow-io/nextflow](https://github.com/nextflow-io/nextflow) |
| **Singularity / Apptainer** | HPC container runtime | BSD-3-Clause | Yes | Yes | [apptainer/apptainer](https://github.com/apptainer/apptainer) |
| **DIAMOND (`v2.2.9`)** | Organellar capture, filtering, **BUSCOrg**, & `--append` | GPL-3.0 | Yes | Yes | [bbuchfink/diamond](https://github.com/bbuchfink/diamond) |
| **Autocycler** | Multi-assembler consensus assembly | GPL-3.0 | Yes | Yes | [rrwick/Autocycler](https://github.com/rrwick/Autocycler) |
| **Flye** | *De novo* assembly (standalone or inside Autocycler) | BSD-3-Clause | Yes | Yes | [mikolmogorov/Flye](https://github.com/mikolmogorov/Flye) |
| **Hifiasm** | *De novo* assembly (standalone or inside Autocycler) | MIT | Yes | Yes | [chhylp123/hifiasm](https://github.com/chhylp123/hifiasm) |
| **Miniasm / Raven / Myloasm / Redbean / metaMDBG / LJA / Ilesta** | Internal/optional Autocycler assemblers | MIT / BSD-3 | Yes | Yes | See Section 4 (individual repositories) |
| **Canu / NextDenovo / Plassembler** | Optional Autocycler assemblers | GPL-3.0 | Yes | Yes | See Section 4 (individual repositories) |
| **Minimap2** | Self-alignment, read mapping, & reference alignment | MIT | Yes | Yes | [lh3/minimap2](https://github.com/lh3/minimap2) |
| **Samtools / HTSlib** | Sorted/indexed BAMs, depth, & read counting | MIT / BSD | Yes | Yes | [samtools/samtools](https://github.com/samtools/samtools) |
| **Medaka** | Optional ONT neural polishing & `pysam` | **ONT Public License** | **Yes** | **Restricted** | [nanoporetech/medaka](https://github.com/nanoporetech/medaka) |
| **MITOS2 (`v2.1.10`)** | *De novo* multi-reference annotation (`Metazoa_RefSeq235`) | MIT | Yes | Yes | [Bernt/MITOS](https://gitlab.com/Bernt/MITOS) |
| **MitoFinder** | Complementary reference-based annotation | MIT | Yes | Yes | [RemiAllio/MitoFinder](https://github.com/RemiAllio/MitoFinder) |
| **HMMER (`3.4`)** | **BUSCOrg** (*BUSCO Organelles*) HMM profiles | BSD-3-Clause | Yes | Yes | [EddyRivasLab/hmmer](https://github.com/EddyRivasLab/hmmer) |
| **INFERNAL (`1.1.5`)** | rRNA/tRNA covariance models (MITOS2 & **BUSCOrg**) | BSD-3-Clause | Yes | Yes | [EddyRivasLab/infernal](https://github.com/EddyRivasLab/infernal) |
| **gbdraw** | Publication circular maps (PNG/SVG) | MIT | Yes | Yes | [satoshikawato/gbdraw](https://github.com/satoshikawato/gbdraw) |
| **Bandage** | GFA assembly graph auditing | GPL-3.0+ | Yes | Yes | [rrwick/Bandage](https://github.com/rrwick/Bandage) |
| **MUMmer4 (`dnadiff`)** | SNP/indel comparative genomics | Artistic-2.0 | Yes | Yes | [mummer4/mummer](https://github.com/mummer4/mummer) |
| **NucDiff** | Structural variant (SV) detection | MPL-2.0 | Yes | Yes | [uio-cels/NucDiff](https://github.com/uio-cels/NucDiff) |
| **NanoPlot** | Optional interactive read QC | MIT | Yes | Yes | [wdecoster/NanoPlot](https://github.com/wdecoster/NanoPlot) |
| **enadownloader** | Public ENA retrieval | MIT | Yes | Yes | [sanger-pathogens/enadownloader](https://github.com/sanger-pathogens/enadownloader) |
| **NCBI SRA Toolkit** | Public NCBI SRA fallback retrieval | Public Domain | Yes | Yes | [ncbi/sra-tools](https://github.com/ncbi/sra-tools) |
| **SeqKit** *(optional)* | Auxiliary FASTQ/FASTA manipulation | MIT | Yes | Yes | [shenwei356/seqkit](https://github.com/shenwei356/seqkit) |
| **Python / NumPy / Matplotlib / Biopython** | Analytical scripts, plotting, & GenBank I/O | PSF / BSD / Biopython | Yes | Yes | [biopython/biopython](https://github.com/biopython/biopython) |
| **NCBI RefSeq 235 / GenBank** | Reference database (`Metazoa_RefSeq235`) | Public Domain | Yes | Yes | [NCBI RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) |

---

## 3. Licensing & Compliance Notes

- **Medaka (`Oxford Nanopore Technologies PLC. Public License`)**: the only non-OSI license in the stack. It is **100% free for academic research** (*Research Purposes*, including grant-funded projects), but restricts commercial use and ONT competitors. In `PULGA`, Medaka polishing is completely optional (`--polishing false`) and users pull the official container directly from Oxford Nanopore.
- **Containers & GPL-3.0**: all GPL-3.0 tools (`DIAMOND`, `Autocycler`, `Bandage`, `Canu`, `NextDenovo`, etc.) run inside independent containers without embedding or linking GPL source code inside `PULGA`. Upstream source repositories are credited above.
- **Databases (`Metazoa_RefSeq235`)**: NCBI RefSeq sequences are Public Domain; RNA covariance models (`ncRNA/*.cm`) inherited from `refseq81m` come from MITOS2 (Donath et al., 2019; Zenodo `10.5281/zenodo.4284483`).

---

## 4. Scientific Publications by Pipeline Stage

If you use `PULGA` in a publication, please cite the foundational paper together with the key tools executed in your workflow:

### Orchestration & Containers
- **Nextflow**: Di Tommaso, P., Chatzou, M., Floden, E. W., Barja, P. P., Palumbo, E., & Notredame, C. (2017). Nextflow enables reproducible computational workflows. *Nature Biotechnology*, 35(4), 316–319. DOI: [`10.1038/nbt.3820`](https://doi.org/10.1038/nbt.3820)
- **Singularity**: Kurtzer, G. M., Sochat, V., & Bauer, M. W. (2017). Singularity: Scientific containers for mobility of compute. *PLoS ONE*, 12(5), e0177459. DOI: [`10.1371/journal.pone.0177459`](https://doi.org/10.1371/journal.pone.0177459)

### Ingestion, QC & Homology Capture
- **DIAMOND**: Buchfink, B., Reuter, K., & Drost, H.-G. (2021). Sensitive protein alignments at tree-of-life scale using DIAMOND. *Nature Methods*, 18(4), 366–368. DOI: [`10.1038/s41592-021-01101-x`](https://doi.org/10.1038/s41592-021-01101-x)
- **NanoPlot / NanoPack2**: De Coster, W., & Rademakers, R. (2023). NanoPack2: population-scale evaluation of long-read sequencing data. *Bioinformatics*, 39(5), btad311. DOI: [`10.1093/bioinformatics/btad311`](https://doi.org/10.1093/bioinformatics/btad311)
- **SeqKit**: Shen, W., Le, S., Li, Y., & Hu, F. (2016). SeqKit: A cross-platform and ultrafast toolkit for FASTA/Q file manipulation. *PLoS ONE*, 11(10), e0163962. DOI: [`10.1371/journal.pone.0163962`](https://doi.org/10.1371/journal.pone.0163962)

### *De Novo* Assembly, Graphs & Mapping
- **Autocycler**: Wick, R. R., Howden, B. P., & Stinear, T. P. (2025). Autocycler: long-read consensus assembly for bacterial genomes. *Bioinformatics*, btaf474. DOI: [`10.1093/bioinformatics/btaf474`](https://doi.org/10.1093/bioinformatics/btaf474)
- **Flye**: Kolmogorov, M., Yuan, J., Lin, Y., & Pevzner, P. A. (2019). Assembly of long, error-prone reads using repeat graphs. *Nature Biotechnology*, 37(5), 540–546. DOI: [`10.1038/s41587-019-0072-8`](https://doi.org/10.1038/s41587-019-0072-8)
- **Hifiasm**: Cheng, H., Concepcion, G. T., Feng, X., Zhang, H., & Li, H. (2021). Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm. *Nature Methods*, 18(2), 170–175. DOI: [`10.1038/s41592-020-01056-5`](https://doi.org/10.1038/s41592-020-01056-5)
- **Canu** *(Autocycler assembler)*: Koren, S., Walenz, B. P., Berlin, K., Miller, J. R., Bergman, N. H., & Phillippy, A. M. (2017). Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation. *Genome Research*, 27(5), 722–736. DOI: [`10.1101/gr.215087.116`](https://doi.org/10.1101/gr.215087.116)
- **Miniasm** *(Autocycler assembler)*: Li, H. (2016). Minimap and miniasm: fast mapping and de novo assembly for noisy long sequences. *Bioinformatics*, 32(14), 2103–2110. DOI: [`10.1093/bioinformatics/btw152`](https://doi.org/10.1093/bioinformatics/btw152)
- **Raven** *(Autocycler assembler)*: Vaser, R., & Šikić, M. (2021). Time- and memory-efficient genome assembly with Raven. *Nature Computational Science*, 1(5), 332–336. DOI: [`10.1038/s43588-021-00073-4`](https://doi.org/10.1038/s43588-021-00073-4)
- **Redbean (`wtdbg2`)** *(Autocycler assembler)*: Ruan, J., & Li, H. (2020). Fast and accurate long-read assembly with wtdbg2. *Nature Methods*, 17(2), 155–158. DOI: [`10.1038/s41592-019-0669-3`](https://doi.org/10.1038/s41592-019-0669-3)
- **Myloasm** *(Autocycler assembler)*: Shaw, J., Marin, M. G., & Li, H. (2025). High-resolution metagenome assembly for modern long reads with myloasm. *bioRxiv*. DOI: [`10.1101/2025.09.05.674543`](https://doi.org/10.1101/2025.09.05.674543) · [bluenote-1577/myloasm](https://github.com/bluenote-1577/myloasm)
- **NextDenovo** *(optional Autocycler assembler)*: Hu, J., Wang, Z., Sun, Z., et al. (2024). NextDenovo: an efficient error correction and accurate assembly tool for noisy long reads. *Genome Biology*, 25, 107. DOI: [`10.1186/s13059-024-03252-4`](https://doi.org/10.1186/s13059-024-03252-4)
- **Plassembler** *(optional Autocycler assembler)*: Bouras, G., Sheppard, A. E., Mallawaarachchi, V., & Vreugde, S. (2023). Plassembler: an automated bacterial plasmid assembly tool. *Bioinformatics*, 39(7), btad409. DOI: [`10.1093/bioinformatics/btad409`](https://doi.org/10.1093/bioinformatics/btad409)
- **metaMDBG** *(optional Autocycler assembler)*: Benoit, G., Raguideau, S., James, R., Phillippy, A. M., Chikhi, R., & Quince, C. (2024). High-quality metagenome assembly from long accurate reads with metaMDBG. *Nature Biotechnology*, 42(9), 1378–1383. DOI: [`10.1038/s41587-023-01983-6`](https://doi.org/10.1038/s41587-023-01983-6)
- **LJA** *(optional Autocycler assembler)*: Bankevich, A., Bzikadze, A. V., Kolmogorov, M., Antipov, D., & Pevzner, P. A. (2022). Multiplex de Bruijn graphs enable genome assembly from long, high-fidelity reads. *Nature Biotechnology*, 40(7), 1075–1081. DOI: [`10.1038/s41587-022-01220-6`](https://doi.org/10.1038/s41587-022-01220-6)
- **Ilesta** *(optional Autocycler assembler)*: Vlaere, Y. *Ilesta: overlap-layout-consensus long-read genome assembler*. [https://github.com/yvlaere/Ilesta](https://github.com/yvlaere/Ilesta)
- **Bandage**: Wick, R. R., Schultz, M. B., Zobel, J., & Holt, K. E. (2015). Bandage: interactive visualization of de novo genome assemblies. *Bioinformatics*, 31(20), 3350–3352. DOI: [`10.1093/bioinformatics/btv383`](https://doi.org/10.1093/bioinformatics/btv383)
- **Minimap2**: Li, H. (2018). Minimap2: pairwise alignment for nucleotide sequences. *Bioinformatics*, 34(18), 3094–3100. DOI: [`10.1093/bioinformatics/bty191`](https://doi.org/10.1093/bioinformatics/bty191)
- **Samtools**: Danecek, P., Bonfield, J. K., Liddle, J., Marshall, J., Ohan, V., Pollard, M. O., Whitwham, A., Keane, T., McCarthy, S. A., Davies, R. M., & Li, H. (2021). Twelve years of SAMtools and BCFtools. *GigaScience*, 10(2), giab008. DOI: [`10.1093/gigascience/giab008`](https://doi.org/10.1093/gigascience/giab008)
- **Medaka**: Oxford Nanopore Technologies. *medaka: Sequence correction provided by ONT Research*. [https://github.com/nanoporetech/medaka](https://github.com/nanoporetech/medaka)

### Functional Annotation, **BUSCOrg** (*BUSCO Organelles*) & Databases
- **MITOS2**: Donath, A., Jühling, F., Al-Arab, M., Bernhart, S. H., Reinhardt, F., Stadler, P. F., Middendorf, M., & Bernt, M. (2019). Improved annotation of protein-coding genes boundaries in metazoan mitochondrial genomes. *Nucleic Acids Research*, 47(20), 10543–10552. DOI: [`10.1093/nar/gkz833`](https://doi.org/10.1093/nar/gkz833)
- **MitoFinder**: Allio, R., Schomaker-Bastos, A., Romiguier, J., Prosdocimi, F., Nabholz, B., & Delsuc, F. (2020). MitoFinder: Efficient automated large-scale extraction of mitogenomic data in target enrichment phylogenomics. *Molecular Ecology Resources*, 20(4), 892–905. DOI: [`10.1111/1755-0998.13160`](https://doi.org/10.1111/1755-0998.13160)
- **HMMER**: Eddy, S. R. (2011). Accelerated Profile HMM Searches. *PLoS Computational Biology*, 7(10), e1002195. DOI: [`10.1371/journal.pcbi.1002195`](https://doi.org/10.1371/journal.pcbi.1002195)
- **INFERNAL**: Nawrocki, E. P., & Eddy, S. R. (2013). Infernal 1.1: 100-fold faster RNA homology searches. *Bioinformatics*, 29(22), 2933–2935. DOI: [`10.1093/bioinformatics/btt509`](https://doi.org/10.1093/bioinformatics/btt509)
- **NCBI RefSeq**: O'Leary, N. A., Wright, M. W., Brister, J. R., et al. (2016). Reference sequence (RefSeq) database at NCBI: current status, taxonomic expansion, and functional annotation. *Nucleic Acids Research*, 44(D1), D733–D745. DOI: [`10.1093/nar/gkv1189`](https://doi.org/10.1093/nar/gkv1189)
- **Biopython**: Cock, P. J. A., Antao, T., Chang, J. T., et al. (2009). Biopython: freely available Python tools for computational molecular biology and bioinformatics. *Bioinformatics*, 25(11), 1422–1423. DOI: [`10.1093/bioinformatics/btp163`](https://doi.org/10.1093/bioinformatics/btp163)

### Visualization & Comparative Genomics
- **gbdraw**: Kawato, S. (2026). *gbdraw: Circular and linear visualization of annotated GenBank files*. *bioRxiv*. DOI: [`10.64898/2026.04.07.716863`](https://doi.org/10.64898/2026.04.07.716863)
- **MUMmer4**: Marçais, G., Delcher, A. L., Phillippy, A. M., Coston, R., Salzberg, S. L., & Zimin, A. (2018). MUMmer4: A fast and versatile genome alignment system. *PLoS Computational Biology*, 14(1), e1005944. DOI: [`10.1371/journal.pcbi.1005944`](https://doi.org/10.1371/journal.pcbi.1005944)
- **NucDiff**: Khelik, K., Lagesen, K., Sandve, G. K., Rognes, T., & Nederbragt, A. J. (2017). NucDiff: in-depth characterization and annotation of differences between two sets of DNA sequences. *BMC Bioinformatics*, 18, 338. DOI: [`10.1186/s12859-017-1748-z`](https://doi.org/10.1186/s12859-017-1748-z)

---

## 5. Primary BibTeX Entries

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
