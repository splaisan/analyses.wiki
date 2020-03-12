Arrived in the lab early 2020 and was tested during the training week with 4 different samples

Lab work & Nucleomics Core performed by KC

## MGI sequencing

* L01: E.Coli MGI internal control WGS _(not analysed yet)_
* L02: Universal Human Ref RNA, Human Brain RNA, + both 25/75% mixtures thereof (MGI Easy RNA library prep)
* L03: 1000G NA12878 cell line WGS _(not analysed yet)_
* L04: 1000G NA19240 cell line WGS

## Novaseq6000 sequencing

* L02: Universal Human Ref RNA, Human Brain RNA, + both 25/75% mixtures thereof (TruSeq Stranded mRNA library prep)

## Publicly available reference data

This data was obtained in order to compare to the local sequence data and compute recall between final results. See linked reports.

* SRA reads for Universal Human Ref RNA and Human Brain RNA
* SRA reads for NA19240
* VCF calls for NA19240 from 1000g and University of Michigan

## Our analysis reports

* [NA19240_platform_evaluation](https://github.com/splaisan/analyses/wiki/NA19240_platform_evaluation) where we call variants in the NA19240 genome both from MGI PE100 reads and from PE100 Illumina reads from the SRA
* [RNASeq_sensitivity_analysis](https://github.com/splaisan/analyses/wiki/RNASeq_sensitivity_analysis) where we compare the sensitivity of the MGI platform when counting gene expression from two cDNA samples and from samples produced after mixing 25/75% of the RNA prior to library preparation.
* [RNASeq_platform_recall](https://github.com/splaisan/analyses/wiki/RNASeq_platform_recall) where we compare STAR gene expression counts obtained from the MGI reads (PE100) and from Illumina Novaseq6000 reads (SE75) obtained from the same initial RNA samples
* [RNASeq_platform_recall_v2](https://github.com/splaisan/analyses/wiki/RNASeq_platform_recall_v2) derived from above but also looking into the effect of read size on the STAR counts.
