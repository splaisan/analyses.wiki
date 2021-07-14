(v1.0, 2021-07-14)

### Table of Contents

**[[Introduction](#introduction)]**

**[[Reports](#reports)]**

* **[[Selective sequencing](#selective)]**
* **[[Variant calling on long read data](#variantcalling)]**

**[[Discussion](#discussion)]**

<hr>

# Introduction

We exemplify here the selective sequencing approach which allows enriching ONT reads mapping to user-chosen regions of interest (panel of genes or a relevant loci).

This method allows a 5 to 10 fold enrichment as compared to full genome sequencing and allows to obtain enough coverage from a single flow-cell where multiple flow-cells would have been required in the case of a large genome.

Note: Our test sample is Saccharomyces cerevisiae (12Mb), which normally does not require enrichment for ONT GridION sequencing, was chosen here for ease.

In order to mimic enrichment, we performed two rounds of sequencing from a single Flow-cell and the same gDNA sample, once aiming at even chromosomes and the once at odd chromosomes. For each run we prepared two libraries using different barcodes in order to assess multiplexing as an option to that protocol.

The merged GridION data was used to call short variants using the **PEPPER margin DeepVariant** docker image or with the snakemake **ont_structural_variant** pipeline.

Two reports are provided as PDF to illustrate the method and confirm its efficiency.

*[[back-to-top](#top)]*  

# Reports

The following reports illustrate the process of adaptive sequencing and variant calling using the ONT GridION platform.

* **[[Adaptive sequencing report|https://github.com/splaisan/analyses/blob/master/uploads/ONT_Selective-seq_Sc/ONT_Selective-seq.pdf]]**
* **[[ONT Variant calling report|https://github.com/splaisan/analyses/blob/master/uploads/ONT_Selective-seq_Sc/ONT_variant_analysis.pdf]]**

*[[back-to-top](#top)]*  

# Discussion

Both the enrichment and variant calling of this yeast gDNA sample were successful and demonstrate the efficiency of selective sequencing and its compatibility with short and large variant calling.

The method is affordable and the variant calling results are competitive with those obtained with short read sequencing. When coverage depth is sufficient, variant phasing can also be obtained and used to better predict functional effect of compound heterozygous variants spaced by several kilobases but present in single reads. Finally, larger variants (SV) can be called and identify genomic events not revealed by short read technologies.

Selective sequencing should also be compatible with de-novo assembly of selected genomic regions (TBD) and resolution of local event otherwise not accessible to reference mapping approaches (copy number, repeat expansion, genome fusions, etc.).

*[[back-to-top](#top)]*  

<hr>

**Please let me know if you find typos or inconsistencies and of course suggest additional tracks using the Issue tracker above**

*&copy;Stephane Plaisance, VIB-Nucleomics Core*