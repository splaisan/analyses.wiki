<sub>_(last edit: 2022-10-04)_</sub>

### Table of Contents

**[[Aim](#aim)]**

**[[Resources](#resources)]**

**[[Analysis & Results](#analysis--results)]**

* **[[Raw Data](#raw-data)]**
* **[[Filtering reads for a 100x genome coverage depth](#filtering-reads-for-a-100x-genome-coverage-depth)]**
* **[[QC of the resulting reads](#qc-of-the-resulting-reads)]**
* **[[De Novo assembly of the reads using Flye](#de-novo-assembly-of-the-reads-using-flye)]**
* **[[QC of the assembly and comparison to s288c](#qc-of-the-assembly-and-comparison-to-s288c)]**
* **[[Assembly polishing with Pilon](#assembly-polishing-with-pilon)]**
* **[[Assembly reference scaffolding with Ragtag](#assembly-reference-scaffolding-with-ragtag)]**
* **[[Compare the corrected and scaffolded assembly to the reference](#compare-the-corrected-and-scaffolded-assembly-to-the-reference)]**
* **[[Add gene annotations to the final assembly using Funannotate](#add-gene-annotations-to-the-final-assembly-using-funannotate)]**

**[[Conclusion](#conclusion)]**

<hr>


## Aim

This tutorial reports the de-novo assembly of the **Saccharomyces cerevisiae S288C** genome using only Sequel-IIe HiFi reads. 

## Resources

''Note: The different steps of the process are largely inspired from existing web-resources and publications. We try to acknowledge them where appropriate but if you feel like a reference is missing, please let us know and it will be amended.''

The steps of this analysis are inspired from a recent benchmarking review by **[Zhang et al](https://doi.org/10.1093/bib/bbac146)** of current assemblers and finishing tools. We selected _Flye_ for assembling the HiFi reads as it combines a good performance, good N50 contig size without too much mis-assemblies (as seen with for instance next-denovo) and ease of use.

### Reference data