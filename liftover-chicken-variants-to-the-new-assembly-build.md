(v1.0, 2022-08-24)

### Table of Contents

**[[Rationale](#rationale)]**

**[[Material](#material)]**

**[[Results](#results)]**

<hr>

# Rationale

A very large database of chicken variants from 863 different individuals was published by **[Wang et al](https://www.nature.com/articles/s41422-020-)** but was obtained after aligning the NGS data to an older chicken reference build (galGal4).

In this short project, we will lift-over the variants to the latest chicken assembly obgtained by the Vertebrate Genomes Consortium using current technologies (galGal7b). 

In order to perform the lift-over, the chromosome names used in the original data first need be adapted to match the UCSC liftover chain content ('chr' is added as contig name prefix)

This project requires the following input files:

* the different reference assemblies (Fasta + .fai + .dict) 

* the correct lift chain files for the two liftover runs

Additional scripts were made in order to rename the contigs and are included below. Other simple unix CLI commands are also documented.

*[[back-to-top](#top)]*  

# Material

The following files were downloaded from the internet to perform the project:

* the simplified **CNDB** VCF file reporting the variants and based on the **galGal4** assembly build. This file was provided by the authors after cutting the genotype columns (>8) which made the original database impossible to download (>400GB). Both files can be found on the MGI FTP repository at: 

  * https://download.big.ac.cn/chickensd/vcf/Global_chicken.GA_without.merge.raw.filter4_final_no3.vcf # (not downloaded due to its size)

  * https://download.big.ac.cn/chickensd/vcf/Global_chicken.GA_without.merge.raw.filter4_final_no3-cut.vcf.gz # (smaller version added in March 2022)

  REM: the chromosome names in this VCF data do not contain the prefix 'chr' and therefore do not match UCSC standards

* ensEMBL Fasta assembly sequence corresponding to the **galGal4** assembly

  * ftp://ftp.ensembl.org//pub/release-80/fasta/gallus_gallus/dna/Gallus_gallus.Galgal4.dna.toplevel.fa.gz

* ensEMBL Fasta assembly sequence corresponding to the **galGal6a** assembly

  * ftp://ftp.ensembl.org/pub/release-106/fasta/gallus_gallus/dna/Gallus_gallus.GRCg6a.dna.toplevel.fa.gz

* ensEMBL Fasta assembly sequence corresponding to the **galGal7b** assembly

  * ftp://ftp.ensembl.org/pub/release-107/fasta/gallus_gallus/dna/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.dna.toplevel.fa.gz

REM: EnsEMBL chromosome names do not contain the prefix 'chr' and additional contigs have ensEMBL names.

* **UCSC Table** liftover chain file for gal4ToGal6 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal4/liftOver/galGal4ToGalGal6.over.chain.gz

* **UCSC Table** liftover chain file for gal6ToGal7 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal6/liftOver/galGal6ToGCF_016699485.2.over.chain.gz


*[[back-to-top](#top)]*  

# Results

The following table shows how dramatically the chicken assembly has evolved across the last four assembly builds. 

The latest build **galGal7b** was obtained using current technologies (PacBio long-reads and genome Hi-C scaffolding) and is therefore much more accurate and complete. 

Chromosomes, absent from previous assemblies, are left blanc. The corresponding missing sequences used to be misassembled within other chromosome scaffolds or placed in un-scaffolded contigs and are not shown in this simple chromosome list.

| chr   |    galGal4 |   galGal6a |   galGal7b |
|-------|-----------:|-----------:|-----------:|
| 1     |  195276750 |  197608386 |  196449156 |
| 2     |  148809762 |  149682049 |  149539284 |
| 3     |  110447801 |  110838418 |  110642502 |
| 4     |   90216835 |   91315245 |   90861225 |
| 5     |   59580361 |   59809098 |   59506338 |
| 6     |   34951654 |   36374701 |   36220557 |
| 7     |   36245040 |   36742308 |   36382834 |
| 8     |   28767244 |   30219446 |   29578256 |
| 9     |   23441680 |   24153086 |   23733309 |
| 10    |   19911089 |   21119840 |   20453248 |
| 11    |   19401079 |   20200042 |   19638187 |
| 12    |   19897011 |   20387278 |   20119077 |
| 13    |   17760035 |   19166714 |   17905061 |
| 14    |   15161805 |   16219308 |   15331188 |
| 15    |   12656803 |   13062184 |   12703657 |
| 16    |     535270 |    2844601 |    2706039 |
| 17    |   10454150 |   10762512 |   11092391 |
| 18    |   11219875 |   11373140 |   11623896 |
| 19    |    9983394 |   10323212 |   10455293 |
| 20    |   14302601 |   13897287 |   14265659 |
| 21    |    6802778 |    6844979 |    6970754 |
| 22    |    4081097 |    5459462 |    4686657 |
| 23    |    5723239 |    6149580 |    6253421 |
| 24    |    6323281 |    6491222 |    6478339 |
| 25    |    2191139 |    3980610 |    3067737 |
| 26    |    5329985 |    6055710 |    5349051 |
| 27    |    5209285 |    8080432 |    5228753 |
| 28    |    4742627 |    5116882 |    5437364 |
| 29    |            |            |     726478 |
| 30    |            |    1818525 |     755666 |
| 31    |            |    6153034 |    2457334 |
| 32    |       1028 |     725831 |     125424 |
| 33    |            |    7821666 |    3839931 |
| 34    |            |            |    3469343 |
| 35    |            |            |     554126 |
| 36    |            |            |     358375 |
| 37    |            |            |     157853 |
| 38    |            |            |     667312 |
| 39    |            |            |     177356 |
| MT    |      16775 |      16775 |      16784 |
| W     |    1248174 |    6813114 |    9109940 |
| Z     |   82363669 |   82529921 |   86044486 |
| ----- | ---------- | ---------- | ---------- |
| Total | 1003053316 | 1050156598 | 1041139641 |



*[[back-to-top](#top)]*  


_last edit 2022-08-24_