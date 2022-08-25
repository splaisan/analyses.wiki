(v1.0, 2022-08-24)

### Table of Contents

**[[Rationale](#rationale)]**

**[[Material](#material)]**

**[[Results](#results)]**

**[[Conclusion](#conclusion)]**

<hr>

# Rationale

A very large database of chicken variants from 863 different individuals was published by **[Wang et al](https://www.nature.com/articles/s41422-020-)** but was obtained after aligning the NGS data to an older chicken reference build (galGal4).

In this short project, we will lift-over the variants to the latest chicken assembly obgtained by the Vertebrate Genomes Consortium using current technologies (galGal7b). 

In order to perform the lift-over, the chromosome names used in the original data first need be adapted to match the UCSC liftover chain content ('chr' is added as contig name prefix)

This project requires the following input files:

* the different reference assemblies (Fasta + .fai + .dict) 

* the correct lift chain files for the two liftover runs

Additional scripts were made in order to rename the contigs and are included below. Other simple unix CLI commands are also documented.

**NOTE**: Liftover is not a perfect process and introduces errors as well as looses information. It is always better to re-align reads to a new assembly and re-call variants rather than lift-over existing variants between builds. However, as this is clearly impossible in the current project, we must take the results as-is and accept that they will contain mistakes.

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

## Comparing 3 different chicken assemblies

The following table shows how dramatically the chicken assembly has evolved across the last four assembly builds (rem: build 5 was not included here arbitrarily as we did not have to work with it). 

The latest build **galGal7b** was obtained using recent technologies (RSII PacBio long-reads, Illumina short reads, as well as Bionano optical and NGS Hi-C scaffolding) and is therefore much more accurate and complete than the former references.

**Table of the chromosome sizes in the three assemblies:**

Chromosomes, absent in a given assembly are left blanc. The corresponding missing sequences used to be misassembled within other chromosome scaffolds or were placed in un-scaffolded contigs and are not shown in this simple chromosome list.

<details><summary>Click to show the table</summary>

|  chr  | galGal4 (2011)|galGal6a (2018)|galGal7b (2021)|
|:-----:|--------------:|--------------:|--------------:|
|   1   |   195.276.750 |   197.608.386 |   196.449.156 |
|   2   |   148.809.762 |   149.682.049 |   149.539.284 |
|   3   |   110.447.801 |   110.838.418 |   110.642.502 |
|   4   |    90.216.835 |    91.315.245 |    90.861.225 |
|   5   |    59.580.361 |    59.809.098 |    59.506.338 |
|   6   |    34.951.654 |    36.374.701 |    36.220.557 |
|   7   |    36.245.040 |    36.742.308 |    36.382.834 |
|   8   |    28.767.244 |    30.219.446 |    29.578.256 |
|   9   |    23.441.680 |    24.153.086 |    23.733.309 |
|   10  |    19.911.089 |    21.119.840 |    20.453.248 |
|   11  |    19.401.079 |    20.200.042 |    19.638.187 |
|   12  |    19.897.011 |    20.387.278 |    20.119.077 |
|   13  |    17.760.035 |    19.166.714 |    17.905.061 |
|   14  |    15.161.805 |    16.219.308 |    15.331.188 |
|   15  |    12.656.803 |    13.062.184 |    12.703.657 |
|   16  |       535.270 |     2.844.601 |     2.706.039 |
|   17  |    10.454.150 |    10.762.512 |    11.092.391 |
|   18  |    11.219.875 |    11.373.140 |    11.623.896 |
|   19  |     9.983.394 |    10.323.212 |    10.455.293 |
|   20  |    14.302.601 |    13.897.287 |    14.265.659 |
|   21  |     6.802.778 |     6.844.979 |     6.970.754 |
|   22  |     4.081.097 |     5.459.462 |     4.686.657 |
|   23  |     5.723.239 |     6.149.580 |     6.253.421 |
|   24  |     6.323.281 |     6.491.222 |     6.478.339 |
|   25  |     2.191.139 |     3.980.610 |     3.067.737 |
|   26  |     5.329.985 |     6.055.710 |     5.349.051 |
|   27  |     5.209.285 |     8.080.432 |     5.228.753 |
|   28  |     4.742.627 |     5.116.882 |     5.437.364 |
|   29  |               |               |       726.478 |
|   30  |               |     1.818.525 |       755.666 |
|   31  |               |     6.153.034 |     2.457.334 |
|   32  |         1.028 |       725.831 |       125.424 |
|   33  |               |     7.821.666 |     3.839.931 |
|   34  |               |               |     3.469.343 |
|   35  |               |               |       554.126 |
|   36  |               |               |       358.375 |
|   37  |               |               |       157.853 |
|   38  |               |               |       667.312 |
|   39  |               |               |       177.356 |
|   MT  |        16.775 |        16.775 |        16.784 |
|   W   |     1.248.174 |     6.813.114 |     9.109.940 |
|   Z   |    82.363.669 |    82.529.921 |    86.044.486 |
| ----- | ------------- | ------------- | ------------- |
| Total | 1.003.053.316 | 1.050.156.598 | 1.041.139.641 |

</details>

## reformatting the CNDB VCF data to include chr prefix in names

A table was built by matching chromosome sizes between the ensembl and UCSC galGal4 reference genomes.
The table shows that chromosomes get a 'chr' prefix and that the MT chromosome is called chrM in the UCSC version.
Other, non-chromosome contigs are not present in the CNDB data and were ignored here as well.

```
# add 'chr' to the original input to match the liftover chain file
cut -f 1,2 galGal4.fa.fai | sort -k 2n,2 | grep -v "_" | grep -v "LGE" >  galGal4.sizes
cat galGal4.sizes | sed -e 's/chr//g' | sed -e 's/M/MT/g' | grep -v "_" > galGal4_no-chr.sizes
join -1 2 -2 2 galGal4.sizes galGal4_no-chr.sizes \
  | sort -k2V,2 \
  | awk 'BEGIN{FS=" "; OFS="\t"}{print $3,$2,$1}' \
  > galGal4.addchr.names.txt
```

**The translation table is as follows (tab-separated columns)**

<details><summary>Click to expand</summary>

|    |       |           |
|----|-------|-----------|
| 1  | chr1  | 195276750 |
| 2  | chr2  | 148809762 |
| 3  | chr3  | 110447801 |
| 4  | chr4  | 90216835  |
| 5  | chr5  | 59580361  |
| 6  | chr6  | 34951654  |
| 7  | chr7  | 36245040  |
| 8  | chr8  | 28767244  |
| 9  | chr9  | 23441680  |
| 10 | chr10 | 19911089  |
| 11 | chr11 | 19401079  |
| 12 | chr12 | 19897011  |
| 13 | chr13 | 17760035  |
| 14 | chr14 | 15161805  |
| 15 | chr15 | 12656803  |
| 16 | chr16 | 535270    |
| 17 | chr17 | 10454150  |
| 18 | chr18 | 11219875  |
| 19 | chr19 | 9983394   |
| 20 | chr20 | 14302601  |
| 21 | chr21 | 6802778   |
| 22 | chr22 | 4081097   |
| 23 | chr23 | 5723239   |
| 24 | chr24 | 6323281   |
| 25 | chr25 | 2191139   |
| 26 | chr26 | 5329985   |
| 27 | chr27 | 5209285   |
| 28 | chr28 | 4742627   |
| 32 | chr32 | 1028      |
| MT | chrM  | 16775     |
| W  | chrW  | 1248174   |
| Z  | chrZ  | 82363669  |

</details>

A custom **awk** script was made to replace the original names both in the header and in the data part of the VCF file based on the table above

<details><summary>Click to show the code</summary>

```
#! /bin/bash
# scriptname: vcf_rename_chr.sh
# ©SP Nucleomics Core 2022-08-24

names=${1}
vcf_in=${2}

awk 'BEGIN{
FS="\t";
OFS="\t";
while (getline < "'"${names}"'")
{
split($0,ft,"\t");
ori=ft[1];
target=ft[2];
nameArr[ori]=target;
}
close("'"${names}"'");

# start main
while (getline < "'"${vcf_in}"'")
{
if ($0~/^#/){
  if ($0~/##contig=/){
    ##contig=<ID=NW_024096042.1,length=58765>
    split($0,ctg,"=");
    split(ctg[3],cname,",");
    contig_ori=cname[1];
    # replace name
    gsub("ID="contig_ori",", "ID="nameArr[contig_ori]",", $0);
    print $0;}
  else {
    print $0;}
  }
else {
  split($0,ft,"\t");
  $1=nameArr[$1];
  print $0;}
}
# end BEGIN
close("'"${vcf_in}"'");
}'
```

</details>

The script was applied with:

```
vcf_rename_chr.sh \
  galGal4.addchr.names.txt \
  <(zcat Global_chicken.GA_without.merge.raw.filter4_final_no3-cut.vcf.gz) \
  > cndb_galGal4_added-chr.vcf
```

The resulting VCF file is ready for liftover

## lift-over the adapted VCF data **from galGal4 to galGal6a**

The liftover command is part of the popular Broad Institute **[Picard toolbox](https://broadinstitute.github.io/picard/)** (version used:2.27.4). 

**NOTE:** _picard.jar LiftoverVcf_ requires a dict file for the reference genome, this was create as shown below with _picard.jar CreateSequenceDictionary_.

<details><summary>Click to show the command</summary>

```
########################
# lift from build 4 to 6
########################

vcf_in=cndb_galGal4_added-chr.vcf
vcf_out=cndb_liftover_galGal6a.vcf
chain=galGal4ToGalGal6.over.chain.gz
reference=galGal6.fa
reject=liftover_4To6_rejected_variants.vcf

# create .dict for target reference
java -jar $PICARD/picard.jar CreateSequenceDictionary -R ${reference}

java -jar $PICARD/picard.jar LiftoverVcf \
  I=${vcf_in} \
  O=${vcf_out} \
  C=${chain} \
  R=${reference} \
  REJECT=${reject} \
  WMC=TRUE
```

</details>

Counting the resulting calls in the converted file and the rejected count returned the following:

```
# count variants per chr
grep -c -v "^#" cndb_liftover_galGal6a.vcf liftover_4To6_rejected_variants.vcf
cndb_liftover_galGal6a.vcf:33133117
liftover_4To6_rejected_variants.vcf:267630

# count rejected by cause
grep -v "^#" liftover_4To6_rejected_variants.vcf | cut -f 7 | sort | uniq -c
 219778 MismatchedRefAllele
  47852 NoTarget
```

## lift over the intermediate file **from galGal6a to galGal7b**

The second liftover step can be done directly on the previous output.

<details><summary>Click to show the command</summary>

```
########################
# lift from build 6 to 7
########################

vcf_in=cndb_liftover_galGal6a.vcf
vcf_out=cndb_liftover_galGal7b.vcf
chain=galGal6ToGCF_016699485.2.over.chain.gz
reference=GCF_016699485.2_bGalGal1.mat.broiler.GRCg7b_genomic.fa
reject=liftover_6To7_rejected_variants.vcf

# create .dict for target reference
java -jar $PICARD/picard.jar CreateSequenceDictionary -R ${reference}

java -jar $PICARD/picard.jar LiftoverVcf \
  I=${vcf_in} \
  O=${vcf_out} \
  C=${chain} \
  R=${reference} \
  REJECT=${reject} \
  WMC=TRUE
```

</details>

Counting the resulting calls in the converted file and the rejected count returned the following:

```
# count variants per chr
grep -c -v "^#" cndb_liftover_galGal7b.vcf liftover_6To7_rejected_variants.vcf
cndb_liftover_galGal7b.vcf:30089119
liftover_6To7_rejected_variants.vcf:3043998

# count by cause
grep -v "^#" liftover_6To7_rejected_variants.vcf | cut -f 7 | sort | uniq -c
2971191 MismatchedRefAllele
  72807 NoTarget
```

## Liftover Results ##

The variants reported in each step were summarized and are shown in the next table. As expected, a number of variants did not make it from one build to the next, some because the target reference was not matching the variant ref (MismatchedRefAllele) and other because the reference region was absent in the target reference (NoTarget). 

However, the amount of rejected data remains relatively small and can be neglected (rem: a larger rejection would be indicative of a technical issue with the data like error in chromosome names or a wrong coordinate system).

## adapt the chromosome names to match the ensEMBL reference used in later analyses

# Conclusion

*[[back-to-top](#top)]*  


_last edit 2022-08-24_