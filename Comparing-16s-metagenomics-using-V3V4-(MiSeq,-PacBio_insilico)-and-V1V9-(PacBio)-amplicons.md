<sub>_(last edit: 2022-02-07)_</sub>

This page reports the comparison of two sequencing platforms for the metagenomics profiling of a synthetic dataset composed of a defined mixture of single genomes.

## DNA Samples

The obtained sample mix, labelled **MSA-1003** is commercially available through ATCC (https://www.atcc.org/products/msa-1003) and was used to prepare libraries sequenced on both Illumina MiSeq and PacBio Sequel-II.

<sub>

```
+-------+-------------------------------------------+
| 18.0% | Streptococcus mutans (ATCC 700610)        |
+-------+-------------------------------------------+
| 18.0% | Staphylococcus epidermidis (ATCC 12228)   |
+-------+-------------------------------------------+
| 18.0% | Rhodobacter sphaeroides (ATCC 17029)      |
+-------+-------------------------------------------+
| 18.0% | Porphyromonas gingivalis (ATCC 33277)     |
+-------+-------------------------------------------+
| 18.0% | Escherichia coli (ATCC 700926)            |
+-------+-------------------------------------------+
| 1.80% | Streptococcus agalactiae (ATCC BAA-611)   |
+-------+-------------------------------------------+
| 1.80% | Staphylococcus aureus (ATCC BAA-1556)     |
+-------+-------------------------------------------+
| 1.80% | Pseudomonas aeruginosa (ATCC 9027)        |
+-------+-------------------------------------------+
| 1.80% | Clostridium beijerinckii (ATCC 35702)     |
+-------+-------------------------------------------+
| 1.80% | Bacillus pacificus (ATCC 10987)           |
+-------+-------------------------------------------+
| 0.18% | Neisseria meningitidis (ATCC BAA-335)     |
+-------+-------------------------------------------+
| 0.18% | Lactobacillus gasseri (ATCC 33323)        |
+-------+-------------------------------------------+
| 0.18% | Helicobacter pylori (ATCC 700392)         |
+-------+-------------------------------------------+
| 0.18% | Cutibacterium acnes (ATCC 11828)          |
+-------+-------------------------------------------+
| 0.18% | Acinetobacter baumannii (ATCC 17978)      |
+-------+-------------------------------------------+
| 0.02% | Schaalia odontolytica (ATCC 17982)        |
+-------+-------------------------------------------+
| 0.02% | Enterococcus faecalis (ATCC 47077)        |
+-------+-------------------------------------------+
| 0.02% | Deinococcus radiodurans (ATCC BAA-816)    |
+-------+-------------------------------------------+
| 0.02% | Bifidobacterium adolescentis (ATCC 15703) |
+-------+-------------------------------------------+
| 0.02% | Bacteroides vulgatus (ATCC 8482)          |
+-------+-------------------------------------------+
```
</sub>

This composition is labelled as **ground-truth** in the analysis below.

## Sequencing data

The sequencing data, publicly available from the NCBI ''Short Read Archive'', was downloaded and converted back to fastQ from the following two accessions:

* PacBio Sequel-II fastq data: [SRX8173258 (SRR11606871)](https://www.ncbi.nlm.nih.gov/sra/SRX8173258[accn])

![SRX8173258_data.png](https://github.com/splaisan/analyses/blob/master/pictures/SRX8173258_data.png)

* Illumina Miseq paired-read (2x300) fastq data: [SRX8184924 (SRR11620781)](https://www.ncbi.nlm.nih.gov/sra/SRX8184924[accn])

![SRX8184924_data.png](https://github.com/splaisan/analyses/blob/master/pictures/SRX8184924_data.png)

## Metagenomics profiling

Not only do we compare here the efficiency of the two platforms but we also evaluate several popular pipelines to select the best suited one for our internal workflow.

We considered here a very commonly used **DADA2** pipeline ([web](https://benjjneb.github.io/dada2/index.html); [doi](https://doi.org/10.1038/nmeth.3869)) as well as the very recent **LotuS-2** workflow integrating several additional tools in a single command ([web](http://lotus2.earlham.ac.uk/); [doi](https://www.biorxiv.org/content/10.1101/2021.12.24.474111v1)).

The very popular **Qiime-2** suite is not considered here as it is still not fully validated for PacBio HiFi long-reads to our knowledge (but it may work from posts read on the [Qiime2 forum](https://github.com/qiime2/q2-dada2/pull/135))
