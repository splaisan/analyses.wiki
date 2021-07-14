(v1.0, 2021-07-14)

### Table of Contents

**[[Introduction](#introduction)]**

**[[Reports](#reports)]**

* **[[Selective sequencing](#selective)]**
* **[[Variant calling on long read data](#variantcalling)]**

**[[Discussion](#discussion)]**

<hr>

# Introduction

We exemplify here the selective sequencing approach which allows enriching ONT reads mapping to user-chosen regions of interest (panel of genes or a relevant loci)

This method allows a 5 to 10 fold enrichment as compared to full genome sequencing and allows to obtain enough coverage from a single flow-cell where multiple flow-cells would have been required in the case of a large genome.

Our test sample is Saccharomyces cerevisiae (12Mb) which normally does not require enrichment for ONT sequzencing but was chosen here for ease.

In order to mimic enrichment, we performed two rounds of sequencing on a single Flow-cell of the same gDNA sample, once aiming at even chromosomes and the second at odd chromosomes. For each run we prepared two libraries using different barcodes in order to assess multiplexing as an option to that protocol.

The GridION data was used to call short variants using the **PEPPER margin DeepVariant** docker image or with the **ont_structurral_variant** snakemake pipeline using the ONT pipeline.

Both reports are provided as PDF to illustrate the method and confirm its efficiency.

*[[back-to-top](#top)]*  

# Reports

The following reports illustrate the process of adaptive sequencing and variant calling using the ONT GridION platform.

* **[[Adaptive sequencing report|https://github.com/splaisan/analyses/blob/master/uploads/ONT_Selective-seq_Sc/ONT_Selective-seq.pdf]]**
* **[[ONT Variant calling report|https://github.com/splaisan/analyses/blob/master/uploads/ONT_Selective-seq_Sc/ONT_variant_analysis.pdf]]**

*[[back-to-top](#top)]*  

# Discussion

*[[back-to-top](#top)]*  

<hr>

**Please let me know if you find typos or inconsistencies and of course suggest additional tracks using the Issue tracker above**

*&copy;Stephane Plaisance, VIB-Nucleomics Core*