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

* the simplified VCF file reporting the variants and based on the **galGal4** assembly build. This file was provided by the authors after cutting the genotype columns (>8) which made the original database impossible to download (>400GB). Both files can be found on the MGI FTP repository at: 

  * https://download.big.ac.cn/chickensd/vcf/Global_chicken.GA_without.merge.raw.filter4_final_no3.vcf # (not downloaded due to its size)

  * https://download.big.ac.cn/chickensd/vcf/Global_chicken.GA_without.merge.raw.filter4_final_no3-cut.vcf.gz # (smaller version added in March 2022)

  REM: the chromosome names in this VCF data do not contain the prefix 'chr' and therefore do not match UCSC standards

* ensEMBL Fasta assembly sequence corresponding to the **galGal4** assembly

  * ftp://ftp.ensembl.org//pub/release-80/fasta/gallus_gallus/dna/Gallus_gallus.Galgal4.dna.toplevel.fa.gz

* ensEMBL Fasta assembly sequence corresponding to the **galGal6a** assembly

  * ftp://ftp.ensembl.org/pub/release-106/fasta/gallus_gallus/dna/Gallus_gallus.GRCg6a.dna.toplevel.fa.gz

* ensEMBL Fasta assembly sequence corresponding to the galGal7b assembly

  * ftp://ftp.ensembl.org/pub/release-107/fasta/gallus_gallus/dna/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.dna.toplevel.fa.gz

REM: EnsEMBL chromosome names do not contain the prefix 'chr' and additional contigs have ensEMBL names.

* liftover chain file for gal4ToGal6 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal4/liftOver/galGal4ToGalGal6.over.chain.gz

* liftover chain file for gal6ToGal7 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal6/liftOver/galGal6ToGCF_016699485.2.over.chain.gz


*[[back-to-top](#top)]*  

# Results

The galGal4 original merged data is distributed as follows:

| chr |   count |
|-----|--------:|
| 1   | 6627786 |
| 2   | 5035344 |
| 3   | 3819303 |
| 4   | 3087744 |
| 5   | 2009099 |
| 6   | 1246694 |
| 7   | 1242964 |
| 8   |  962781 |
| 9   |  829167 |
| 10  |  684155 |
| 11  |  628646 |
| 12  |  682109 |
| 13  |  606985 |
| 14  |  518058 |
| 15  |  414081 |
| 16  |   10553 |
| 17  |  337482 |
| 18  |  358253 |
| 19  |  322324 |
| 20  |  460561 |
| 21  |  223890 |
| 22  |  128111 |
| 23  |  190667 |
| 24  |  211985 |
| 25  |   56376 |
| 26  |  171461 |
| 27  |  152618 |
| 28  |  146739 |
| 32  |      34 |
| W   |   14165 |
| Z   | 2220612 |




*[[back-to-top](#top)]*  


_last edit 2022-08-24_