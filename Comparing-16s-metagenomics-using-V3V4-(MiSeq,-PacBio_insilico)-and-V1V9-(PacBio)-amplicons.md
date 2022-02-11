<sub>_(last edit: 2022-02-11)_</sub>

## Aim

This page reports the comparison of two sequencing platforms and several analysis tools for the metagenomics profiling of a synthetic dataset composed of a defined mixture of individual bacterial genomes.

Several parameters are explored including:

* the 16S classification efficiency from short and long reads
* the difference between raw PacBio raw subreads (error rate ~10%) and their CCS HiFI consensus versions (error rate <0.2%)
* the effect of sequencing coverage depth on 16S classification
* the difference between results obtained using different popular pipelines

The aim of this comparison is to select the best suited setup one for our internal workflow.

## DNA Samples

The sample mix, labelled **MSA-1003** is commercially available through ATCC (https://www.atcc.org/products/msa-1003) and was used to prepare libraries sequenced on both Illumina MiSeq and PacBio Sequel-II.

This mock metagenome community is composed of 20 bacterial organisms mixed at relative amounts differing by 900-fold from highest to lowest. 

  <details><summary>details</summary>
  <p>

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

  </p>
  </details>




This composition is further referred to as **ground-truth**.

## Sequencing data

The read files correspond to two Sequel II SMRT Cell 8M runs containing 5.6M sequencing reads (aka. polymerase reads) with 59.1 Gb of HiFi sequences after CCS which corresponds to between ~3 and ~5,000-fold coverage of the individual bacterial genomes. The average read length is 10.5kb with an average RQ value of 35.

The sequencing data, publicly available from the NCBI ''Short Read Archive'', was downloaded and converted back to fastQ from the following accessions:

* PacBio Sequel-II fastq (from bam) WGS **raw subreads before CCS**

  * **run1**: [SRX8857529 (SRR12358170)](https://www.ncbi.nlm.nih.gov/sra/SRX8857529[accn])

  * **run2**: [SRX8857529 (SRR12371719)](https://www.ncbi.nlm.nih.gov/sra/SRX8857529[accn])

    <details><summary>info</summary>
    <p>
  
    ![SRX8857529_data.png](https://github.com/splaisan/analyses/blob/master/pictures/SRX8857529_data.png)
  
    </p>
    </details>

* PacBio Sequel-II fastq WGS **HiFi reads from CCS of the merged above two runs**: 
  * [SRX8173258 (SRR11606871)](https://www.ncbi.nlm.nih.gov/sra/SRX8173258[accn])

    <details><summary>info</summary>
    <p>
  
    ![SRX8173258_data.png](https://github.com/splaisan/analyses/blob/master/pictures/SRX8173258_data.png)</div>
  
    </p>
    </details>

* Illumina Miseq paired-read (2x300) fastq data: [SRX8184924 (SRR11620781)](https://www.ncbi.nlm.nih.gov/sra/SRX8184924[accn])

    <details><summary>info</summary>
    <p>
    
    ![SRX8184924_data.png](https://github.com/splaisan/analyses/blob/master/pictures/SRX8184924_data.png)
    
      * metrics for the Illumina PE600 paired reads (V3V4 amplicons)
    
      | dataset       |  reads  | tot length  |
      |---------------|--------:|------------:|
      | SRR11620781_1 | 409'421 | 122'826'300 |
      | SRR11620781_2 | 409'421 | 122'826'300 |
    
    </p>
    </details>

## PacBio Data pre-processing

The SRA PacBio data is not amplicon but *whole genome sequencing* (WGS) read data used to denovo assemble a mock community <sup>[1](#Hon2020)</sup>. It can be fed to the LotuS2 pipeline as such but the classification will take a lot of overhead time due to non-16S containing reads.

In order to speed-up the process, we fist process the WGS data with our previously developed **[InSilico_PCR pipeline](https://github.com/Nucleomics-VIB/InSilico_PCR)** to trim 16S-containing reads and produce **in-silico 16S amplicon data**.

The InSilico_PCR pipeline is run with two sets of primer sequences in order to produce:

The next figure shows arrows indicating the location of the 16S primers used here in the context of the E. coli reference genome (*NC000913*).

 ![16S_regions](https://github.com/splaisan/analyses/blob/master/pictures/16S_primers.png?raw=true)

 ![16S_regions](https://github.com/splaisan/analyses/blob/master/pictures/16S_regions_Yang.png) taken from <sup id="a5">[5](#f5)</sup>

* **V1-V9**: full-length 16S (~1.7kb) amplicon<br>
  **27F**="AGAGTTTGATCMTGGCTCAG"<br>
  **1492Rw**="CGGTWACCTTGTTACGACTT"

* **V3-V4**: Illumina-like shorter (~0.6kb) amplicon<br>
  **337F**="GACTCCTACGGGAGGCWGCAG"<br>
  **805R**=GACTACHVGGGTATCTAATCC"

* **16S-23S**: ONT / PacBio long amplicon (~4.4kb) including the full 16S = ITS + 23S (5' fragment)<br>
  **16S_8F**="AGRGTTYGATYMTGGCTCAG"<br>
  **23S_2490R**=CGACATCGAGGTGCCAAAC"

NOTE: more primer sets can be used to produce data similar to that published in <sup>[2](#johnson2019)</sup>

```
# example command with edited script
/opt/biotools/InSilico_PCR/InSilico_PCR.sh ./SRR11606871.fq.gz
```

The raw WGS data fed to the _InSilicoPCR_ pipeline was as follows:

| dataset     | WGS reads  |    total bps    | avg length |
|-------------|-----------:|----------------:|-----------:|
| SRR12358170 | 57'269'742 | 511'610'523'859 |      8'933 |
| SRR12371719 | 57'005'189 | 507'041'536'716 |      8'895 |
| SRR11606871§ |  5'646'628 |  59'145'712'992 |     10'475 |

§ HiFi reads resulting from the the CCS analysis of the above two subread datasets

### In-Silico extracted sequences were analyzed and returned the following metrics:

* metrics for the V3-V4 16S extracted reads

  | dataset     |   reads   |  %tot  |  total bps  | avg len | copy nbr |
  |-------------|----------:|-------:|------------:|--------:|---------:|
  | SRR12358170 |   421'092 |   0.7% | 246'785'634 |     586 |  421'136 |
  | SRR12371719 |   397'226 |   0.7% | 232'345'807 |     585 |  397'172 |
  | SRR11606871 |    85'819 |   1.5% |  42'400'826 |     494 |   85'832 |

* metrics for the V1-V9 16S extracted reads

  | dataset     |   reads   |  %tot  |  total bps  | avg len | copy nbr |
  |-------------|----------:|-------:|------------:|--------:|---------:|
  | SRR12358170 |   432'260 |   0.7% | 746'990'559 |   1'728 |  432'286 |
  | SRR12371719 |   418'882 |   0.7% | 722'107'369 |   1'724 |  418'886 |
  | SRR11606871 |    80'242 |   1.4% | 134'994'486 |   1'682 |   80'258 |


## Metagenomics profiling

Because we work here with both short and long-read data, we considered the very commonly used **DADA2** pipeline ([web](https://benjjneb.github.io/dada2/index.html) <sup>[3](#callahan2016)</sup>) as well as the more recent **LotuS2** workflow integrating several additional tools in a single command ([web](http://lotus2.earlham.ac.uk/) <sup>[4](#Ozkurt2021)</sup>).

The also very popular **Qiime-2** suite is not included as it is still not fully validated for PacBio HiFi long-reads (to our knowledge), but it may also as read work from posts on the [Qiime2 forum](https://github.com/qiime2/q2-dada2/pull/135)).

Please share with us your own successful experience using Qiime or other tools for a similar purpose.

## LotuS2 analysis of the different datasets

[[https://github.com/splaisan/analyses/blob/master/pictures/lotus2.png|width=400px]]

The LotuS2 pipeline (v2.19) was run on all samples using a configuration file with metadata.

* metadata for the Ilumina paired reads

  <sub>

  ```
  #SampleID       fastqFile       SequencingRun   CombineSamples  ForwardPrimer   ReversePrimer
  SMA-1003_Is     reads/SRR11620781_1.fq.gz,reads/SRR11620781_2.fq.gz       run_MyS I       CCTACGGGNGGCWGCAG       GACTACHVGGGTATCTAATCC
  ```
  
  </sub>

* metadata for the PacBio reads

  <sub>

  ```
  #SampleID       fastqFile       SequencingRun   CombineSamples  ForwardPrimer   ReversePrimer
  SMA-1003_P1s    reads/SRR12358170_filtered_337F_805R.fq.gz      runPB1          A       CCTACGGGNGGCWGCAG       GACTACHVGGGTATCTAATCC
  SMA-1003_P2s    reads/SRR12371719_filtered_337F_805R.fq.gz      runPB2          A       CCTACGGGNGGCWGCAG       GACTACHVGGGTATCTAATCC
  SMA-1003_P3s    reads/SRR11606871_filtered_337F_805R.fq.gz      runPB3  B       CCTACGGGNGGCWGCAG       GACTACHVGGGTATCTAATCC
  SMA-1003_P1L    reads/SRR12358170_filtered_27F_1492Rw.fq.gz     runPB1  C       AGAGTTTGATCMTGGCTCAG    CGGTWACCTTGTTACGACTT
  SMA-1003_P2L    reads/SRR12371719_filtered_27F_1492Rw.fq.gz     runPB2  C       AGAGTTTGATCMTGGCTCAG    CGGTWACCTTGTTACGACTT
  SMA-1003_P3L    reads/SRR11606871_filtered_27F_1492Rw.fq.gz     runPB3  D       AGAGTTTGATCMTGGCTCAG    CGGTWACCTTGTTACGACTT
  SMA-1003_P1X    reads/SRR12358170_filtered_16S_8F_23S_2490R.fq.gz     runPB1  E       AGRGTTYGATYMTGGCTCAG    CGACATCGAGGTGCCAAAC
  SMA-1003_P2X    reads/SRR12371719_filtered_16S_8F_23S_2490R.fq.gz     runPB2  E       AGRGTTYGATYMTGGCTCAG    CGACATCGAGGTGCCAAAC
  SMA-1003_P3X    reads/SRR11606871_filtered_16S_8F_23S_2490R.fq.gz     runPB3  F       AGRGTTYGATYMTGGCTCAG    CGACATCGAGGTGCCAAAC
  ```

  </sub>

## LotuS2 References

The following references were extracted from citations.txt in the LotuS2 result folder

* LotuS 2.19: Hildebrand F, Tadeo RY, Voigt AY, Bork P, Raes J. 2014. LotuS: an efficient and user-friendly OTU processing pipeline. Microbiome 2: 30.

* SILVA 16S/18S database - Yilmaz P, Parfrey LW, Yarza P, Gerken J, Pruesse E, Quast C, Schweer T, Peplies J, Ludwig W, Glockner FO (2014) The SILVA and "All-species Living Tree Project (LTP)" taxonomic frameworks. Nucleic Acid Res. 42:D643-D648 

* VSEARCH v2.15.0 (chimera de novo / ref; OTU alignments): Rognes T, Flouri T, Nichols B, Quince C, Mahé F. 2016. VSEARCH: A versatile open source tool for metagenomics. PeerJ 2016:1–22.

* Poisson binomial model based read filtering: Fernando Puente-Sánchez, Jacobo Aguirre, Víctor Parro (2015).A novel conceptual approach to read-filtering in high-throughput amplicon sequencing studies. Nucleic Acids Res.(2015).

* DADA2 ASV clustering - Callahan BJ, McMurdie PJ, Rosen MJ, et al. DADA2: High-resolution sample inference from Illumina amplicon data. Nat Methods 2016;13:581–3. doi:10.1038/nmeth.3869

* Offtarget removal (against phiX): Bedarf, J.R., Beraza, N., (2021). Much ado about nothing? Off-target amplification can lead to false-positive bacterial brain microbiome detection in healthy and Parkinson's disease individuals. Microbiome 9, 75.

* minimap2 v2.17 used in offtarget aligments: Li H. 2018. Minimap2: pairwise alignment for nucleotide sequences. Bioinformatics 34:3094–3100.

* Lambda taxonomic similarity search: Hauswedell H, Singer J, Reinert K. 2014. Lambda: the local aligner for massive biological data. Bioinformatics 30: i349-i355

Phylogenetic tree building

* Katoh K, Misawa K, Kuma K, Miyata T. MAFFT: a novel method for rapid multiple sequence alignment based on fast Fourier transform. Nucleic Acids Res. 2002;30(14):3059-3066. doi:10.1093/nar/gkf436Nguyen, L.-T., Schmidt, H. A., von Haeseler, A. & Minh, B. Q. IQ-TREE: A Fast and Effective Stochastic Algorithm for Estimating Maximum-Likelihood Phylogenies. Mol. Biol. Evol. 32, 268–274 (2015).

## References

<a name="Hon2020">1</a>: Hon et al, 2020 ([doi](https://doi.org/10.1038/s41597-020-00743-4))<br>
<a name="johnson2019">2</a>: Johnson et al, 2019 ([doi](https://doi.org/10.1038/s41467-019-13036-1))<br>
<a name="callahan2016">3</a>: Callahan et al, 2016 ([doi](https://doi.org/10.1038/nmeth.3869))<br>
<a name="Ozkurt2021">4</a>: Ozkurt et al, 2021([doi](https://www.biorxiv.org/content/10.1101/2021.12.24.474111v1))<br>
<a name="Yang2016">5</a>: Yang et al, 2016([doi](https://doi.org/10.1186/s12859-016-0992-y))<br>