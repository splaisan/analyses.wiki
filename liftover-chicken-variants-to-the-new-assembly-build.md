(v1.0, 2022-08-24)

### Table of Contents

**[[Rationale](#rationale)]**

**[[Material](#material)]**

**[[Results](#results)]**

<hr>

# Rationale

A very large database of chicken variants from 863 different individuals was published by '''[Wang et al](https://www.nature.com/articles/s41422-020-)''' but was obtained after aligning the NGS data to an older cheicken reference build (galGal4).

In this short project, we will lift-over the variants to the latest chicken assembly. 

This multistep process requires:

* the reference sequence of the new assembly (Fasta) 

* the correct lift chain file matching both the assembly used to call the variants and the new assembly (contigs/chromosomes names need to fully match the two assemblies)

Because we use an EnsEMBl fasta file for the new assembly (), the names of the contigs do n,oot match those present in the chain file (obtained from the UCSC and using NCBI sequence names)

For this reason, we also need to swap names at different stages of the analysis, which will be done using custom scripts.

*[[back-to-top](#top)]*  

# Material

The following files were downloaded from the internet to perform the project:

* the simplified VCF file reporting the variants and based on the galGal4 assembly build. This file was provided by the authors after cutting the genotype columns (>8) which made the originaal database impossible to download (>400GB). Both files can be found on the MGI FTP repository at: 

* ensEMBL Fasta assembly sequence corresponding to the galGal6a assembly (chromosome names do not contain the prefix 'chr' and additional contigs have ensEMBL names.

  * ftp://download.big.ac.cn/chickensd/vcf/Global_chicken.GA_without.merge.raw.filter4_final_no3.vcf

  * https://download.big.ac.cn/chickensd/vcf/Global_chicken.GA_without.merge.raw.filter4_final_no3-cut.vcf.gz

* ensEMBL Fasta assembly sequence corresponding to the galGal6a assembly (chromosome names do not contain the prefix 'chr' and additional contigs have ensEMBL names.

  * http://ftp.ensembl.org/pub/release-106/fasta/gallus_gallus/dna/Gallus_gallus.GRCg6a.dna.toplevel.fa.gz

* ensEMBL Fasta assembly sequence corresponding to the galGal7b assembly (chromosome names do not contain the prefix 'chr' and additional contigs have ensEMBL names.

  * http://ftp.ensembl.org/pub/release-107/fasta/gallus_gallus/dna/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.dna.toplevel.fa.gz

* liftover chain file for gal4ToGal6 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal4/liftOver/galGal4ToGalGal6.over.chain.gz

* liftover chain file for gal6ToGal7 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal6/liftOver/galGal6ToGCF_016699485.2.over.chain.gz


*[[back-to-top](#top)]*  

# Results

The galGal4 original merged data is distributed as follows:

<sub>| chr |   count |</sub>

<sub>| chr |   count |</sub>

<sub>|-----|--------:|</sub>

<sub>| 1   | 6627786 |</sub>

<sub>| 2   | 5035344 |</sub>

<sub>| 3   | 3819303 |</sub>

<sub>| 4   | 3087744 |</sub>

<sub>| 5   | 2009099 |</sub>

<sub>| 6   | 1246694 |</sub>

<sub>| 7   | 1242964 |</sub>

<sub>| 8   |  962781 |</sub>

<sub>| 9   |  829167 |</sub>

<sub>| 10  |  684155 |</sub>

<sub>| 11  |  628646 |</sub>

<sub>| 12  |  682109 |</sub>

<sub>| 13  |  606985 |</sub>

<sub>| 14  |  518058 |</sub>

<sub>| 15  |  414081 |</sub>

<sub>| 16  |   10553 |</sub>

<sub>| 17  |  337482 |</sub>

<sub>| 18  |  358253 |</sub>

<sub>| 19  |  322324 |</sub>

<sub>| 20  |  460561 |</sub>

<sub>| 21  |  223890 |</sub>

<sub>| 22  |  128111 |</sub>

<sub>| 23  |  190667 |</sub>

<sub>| 24  |  211985 |</sub>

<sub>| 25  |   56376 |</sub>

<sub>| 26  |  171461 |</sub>

<sub>| 27  |  152618 |</sub>

<sub>| 28  |  146739 |</sub>

<sub>| 32  |      34 |</sub>

<sub>| W   |   14165 |</sub>

<sub>| Z   | 2220612 |</sub>

*[[back-to-top](#top)]*  


_last edit 2022-08-24_