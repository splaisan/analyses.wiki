# Aims

* perform a full germline variant analysis on 4 rat samples (Illumina NovaSeq6000, PE300) using **Google Deepvariant** (or other standard tools)

* compare the resources and timeline between cpu-only and GPU executions.

  * evaluate running this code on a local server or using the [VIB DataCore](https://docs.datacore.vib.be/) (VIB access only) infrastructure and summarize the cost associated with such pipelines

  * explore workflow solutions to streamline the pipeline and run it in a more automated way in the future.

# Introduction

**Google DeepVariant** is an advanced deep learning-powered variant caller that transforms genetic variant identification into an image classification problem. By converting aligned sequencing reads into multi-dimensional pileup images, the tool uses a convolutional neural network to accurately classify genomic positions as variant or non-variant. **NVIDIA Parabricks** has accelerated DeepVariant to extensively use GPUs, enabling 30x WGS analysis in about 25 minutes instead of hours[7].

The **Genome Analysis Toolkit (GATK)**, developed by the Broad Institute, is considered the industry standard for identifying SNPs and indels in germline DNA and RNAseq data. **NVIDIA Parabricks has implemented GPU-accelerated versions of GATK tools**, delivering up to 60x faster runtimes while producing functionally equivalent results to the CPU-native GATK versions[2][4].

While both tools are available on cloud platforms, we limit ourselves here to using our local server infrastructure as well as evaluate the use of the VIB DataCore resources which includes GPU-powered power-nodes.

We will run the analysis of **four rat genome datasets** (part of the [PRJNA1127611](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1127611)) BioProject accessible through the NCBI SRA. We selected control samples in that large cancer project to produce a small cohort of 'normal' individual rat genomes that can be analyzed with various workflows and monitored for analysis resource and runtime.

References:
- Poplin et al. (2018) Nature Biotechnology
- DeepVariant GitHub: https://github.com/google/deepvariant
- GATK - Broad Institute: https://gatk.broadinstitute.org/hc/en-us
- NVIDIA Parabricks: https://docs.nvidia.com/clara/parabricks/latest/documentation/tooldocs/man_deepvariant.html

Citations:
[1] https://docs.nvidia.com/clara/parabricks/latest/documentation/tooldocs/man_deepvariant.html
[2] https://docs.nvidia.com/clara/parabricks/latest/documentation/tooldocs/man_germline.html
[3] https://docs.nvidia.com/clara/parabricks/latest/tutorials/dvtraining.html
[4] https://www.drugdiscoverytrends.com/expanding-genomic-analysis-nvidia-parabricks-amazon-omics/
[5] https://build.nvidia.com/nvidia/parabricks-deepvariant
[6] https://docs.nvidia.com/clara/parabricks/latest/welcome-to-nvidia-parabricks-v4-3-1.1.pdf
[7] https://docs.nvidia.com/clara/parabricks/3.8.0/documentation/tooldocs/man_deepvariant.html
[8] https://pmc.ncbi.nlm.nih.gov/articles/PMC10230726/
[9] https://terra.bio/accelerated-deepvariant-retraining-tool-for-accurate-variant-calling-in-nvidia-parabricks-4-1-on-terra/
[10] https://www.prnewswire.com/news-releases/complete-genomics-integrates-nvidia-parabricks-to-offer-researchers-faster-more-cost-effective-and-accurate-genomic-sequencing-analysis-302289252.html
[11] https://docs.nvidia.com/clara/parabricks/latest/Tutorials/deepvariant-training-using-parabricks.pdf