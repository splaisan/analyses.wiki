(v1.0, 2022-08-24)

### Table of Contents

**[[Rationale](#rationale)]**

**[[Material](#material)]**

**[[Results](#results)]**

**[[Conclusion](#conclusion)]**

<hr>

# Rationale

A very large database of chicken variants from 863 different individuals was published by **[Wang et al](https://www.nature.com/articles/s41422-020-0349-y)** but was obtained after aligning the NGS data to an older chicken reference build (**galGal4**).

In this short project, we will lift-over the variants to the latest chicken assembly obtained by the Vertebrate Genomes Consortium using current technologies (**galGal7b | GCF_016699485.2**). 

In order to perform the lift-over, the chromosome names used in the original data first need be adapted to match the UCSC lift-over chain content ('chr' is added as contig name prefix)

This project requires the following input files:

* the different reference assemblies (Fasta + .fai + .dict) 

* the correct lift chain files for the two lift-over runs

Additional scripts were made in order to rename the contigs and are included below. Other simple unix CLI commands are also documented.

**NOTE**: Lift-over is not a perfect process and introduces errors as well as looses information. It is always better to re-align reads to a new assembly and re-call variants rather than lift-over existing variants between builds. However, as this is clearly impossible in the current project, we must take the results as-is and accept that they will contain mistakes.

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

* **UCSC Table** lift-over chain file for gal4ToGal6 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal4/liftOver/galGal4ToGalGal6.over.chain.gz

* **UCSC Table** lift-over chain file for gal6ToGal7 conversion (with UCSC/NCBI contig/chromosome names)

  * https://hgdownload.soe.ucsc.edu/goldenPath/galGal6/liftOver/galGal6ToGCF_016699485.2.over.chain.gz

*[[back-to-top](#top)]*  

# Results

## Comparing 3 different chicken assemblies

The following table shows how dramatically the chicken assembly has evolved across the last four assembly builds (rem: build 5 was not included here arbitrarily as we did not have to work with it). 

The latest build **galGal7b** was obtained using recent technologies (RSII PacBio long-reads, Illumina short reads, as well as Bionano optical and NGS Hi-C scaffolding) and is therefore much more accurate and complete than the former references.

**Table of the chromosome sizes in the three assemblies:**

Chromosomes, absent in a given assembly are left blanc. The corresponding missing sequences used to be misassembled within other chromosome scaffolds or were placed in un-scaffolded contigs and are not shown in this simple chromosome list.

<details><summary>Click to show the table</summary>

<sup>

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

</sup>

</details>

*[[back-to-top](#top)]*  

## Reformatting the CNDB VCF data to include chr prefix in names

A table was built by matching chromosome sizes between the ensEMBL and UCSC galGal4 reference genomes.
The table shows that chromosomes get a 'chr' prefix and that the MT chromosome is called chrM in the UCSC version.
Other, non-chromosome contigs are not present in the CNDB data and were ignored here as well.

```
# add 'chr' to the original input to match the lift-over chain file
cut -f 1,2 galGal4.fa.fai | sort -k 2n,2 | grep -v "_" | grep -v "LGE" >  galGal4.sizes
cat galGal4.sizes | sed -e 's/chr//g' | sed -e 's/M/MT/g' | grep -v "_" > galGal4_no-chr.sizes
join -1 2 -2 2 galGal4.sizes galGal4_no-chr.sizes \
  | sort -k2V,2 \
  | awk 'BEGIN{FS=" "; OFS="\t"}{print $3,$2,$1}' \
  > galGal4.addchr.names.txt
```

**The translation table is as follows (tab-separated columns)**

<details><summary>Click to expand</summary>

<sup>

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

</sup>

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

The resulting VCF file is ready for lift-over

*[[back-to-top](#top)]*  

## lift-over the adapted VCF data **from galGal4 to galGal6a**

The lift-over command is part of the popular Broad Institute **[Picard toolbox](https://broadinstitute.github.io/picard/)** (version used:2.27.4). 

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

*[[back-to-top](#top)]*  

## lift over the intermediate file **from galGal6a to galGal7b**

The second lift-over step can be done directly on the previous output.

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

*[[back-to-top](#top)]*  

## adapt the chromosome names to match the ensEMBL reference used in later analyses

A table was created to translate UCSC/NCBI contig names into EnsEMBL-like names and used to create a new copy of the lift-over VCF

```
# create translation table for galGal7b
ucscfai=GCF_016699485.2_bGalGal1.mat.broiler.GRCg7b_genomic.fa.fai
ensemblfai=Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.dna.toplevel.fa.fai

cut -f 1,2 ${ucscfai} | sort -k 2n,2 > ucsc.sizes
cut -f 1,2 ${ensblfai} | sort -k 2n,2 > ensembl.sizes

join -1 2 -2 2 ensembl.sizes ucsc.sizes \
  | sort -k2V,2 \
  | awk 'BEGIN{FS=" "; OFS="\t"}{print $3,$2,$1}' \
  > galGal7b.names.txt
```

<details><summary>Click to expand</summary>

<sup>

|                |                   |           |
|----------------|-------------------|----------:|
| NC_052532.1    | 1                 | 196449156 |
| NC_052533.1    | 2                 | 149539284 |
| NC_052534.1    | 3                 | 110642502 |
| NC_052535.1    | 4                 |  90861225 |
| NC_052536.1    | 5                 |  59506338 |
| NC_052537.1    | 6                 |  36220557 |
| NC_052538.1    | 7                 |  36382834 |
| NC_052539.1    | 8                 |  29578256 |
| NC_052540.1    | 9                 |  23733309 |
| NC_052541.1    | 10                |  20453248 |
| NC_052542.1    | 11                |  19638187 |
| NC_052543.1    | 12                |  20119077 |
| NC_052544.1    | 13                |  17905061 |
| NC_052545.1    | 14                |  15331188 |
| NC_052546.1    | 15                |  12703657 |
| NC_052547.1    | 16                |   2706039 |
| NC_052548.1    | 17                |  11092391 |
| NC_052549.1    | 18                |  11623896 |
| NC_052550.1    | 19                |  10455293 |
| NC_052551.1    | 20                |  14265659 |
| NC_052552.1    | 21                |   6970754 |
| NC_052553.1    | 22                |   4686657 |
| NC_052554.1    | 23                |   6253421 |
| NC_052555.1    | 24                |   6478339 |
| NC_052556.1    | 25                |   3067737 |
| NC_052557.1    | 26                |   5349051 |
| NC_052558.1    | 27                |   5228753 |
| NC_052559.1    | 28                |   5437364 |
| NC_052560.1    | 29                |    726478 |
| NC_052561.1    | 30                |    755666 |
| NC_052562.1    | 31                |   2457334 |
| NC_052563.1    | 32                |    125424 |
| NC_052564.1    | 33                |   3839931 |
| NC_052565.1    | 34                |   3469343 |
| NC_052566.1    | 35                |    554126 |
| NC_052567.1    | 36                |    358375 |
| NC_052568.1    | 37                |    157853 |
| NC_052569.1    | 38                |    667312 |
| NC_052570.1    | 39                |    177356 |
| NW_024095932.1 | JAENSK010000001.1 |     42181 |
| NW_024095933.1 | JAENSK010000002.1 |     76880 |
| NW_024095934.1 | JAENSK010000033.1 |     38338 |
| NW_024095935.1 | JAENSK010000034.1 |     50781 |
| NW_024095936.1 | JAENSK010000082.1 |     24491 |
| NW_024095937.1 | JAENSK010000083.1 |     23670 |
| NW_024095938.1 | JAENSK010000291.1 |     64959 |
| NW_024095940.1 | JAENSK010000294.1 |     24076 |
| NW_024095941.1 | JAENSK010000295.1 |     27394 |
| NW_024095942.1 | JAENSK010000296.1 |     76531 |
| NW_024095943.1 | JAENSK010000383.1 |     39239 |
| NW_024095944.1 | JAENSK010000384.1 |     52620 |
| NW_024095945.1 | JAENSK010000409.1 |     89875 |
| NW_024095946.1 | JAENSK010000410.1 |     52746 |
| NW_024095949.1 | JAENSK010000416.1 |     72078 |
| NW_024095950.1 | JAENSK010000417.1 |     54963 |
| NW_024095951.1 | JAENSK010000418.1 |     43198 |
| NW_024095952.1 | JAENSK010000419.1 |    105149 |
| NW_024095953.1 | JAENSK010000420.1 |     70221 |
| NW_024095954.1 | JAENSK010000437.1 |     62499 |
| NW_024095955.1 | JAENSK010000438.1 |     52169 |
| NW_024095957.1 | JAENSK010000448.1 |     52716 |
| NW_024095958.1 | JAENSK010000449.1 |     31960 |
| NW_024095960.1 | JAENSK010000452.1 |     44029 |
| NW_024095967.1 | JAENSK010000459.1 |    183934 |
| NW_024095968.1 | JAENSK010000460.1 |     56170 |
| NW_024095969.1 | JAENSK010000461.1 |    147375 |
| NW_024095970.1 | JAENSK010000462.1 |    123103 |
| NW_024095971.1 | JAENSK010000465.1 |     56291 |
| NW_024095972.1 | JAENSK010000466.1 |     61860 |
| NW_024095963.1 | JAENSK010000477.1 |     39716 |
| NW_024095964.1 | JAENSK010000478.1 |     39622 |
| NW_024095965.1 | JAENSK010000479.1 |     28486 |
| NW_024095973.1 | JAENSK010000483.1 |     60241 |
| NW_024095974.1 | JAENSK010000484.1 |    122554 |
| NW_024095975.1 | JAENSK010000526.1 |    103662 |
| NW_024095976.1 | JAENSK010000527.1 |     96352 |
| NW_024095979.1 | JAENSK010000532.1 |    102867 |
| NW_024095980.1 | JAENSK010000533.1 |     75790 |
| NW_024095981.1 | JAENSK010000534.1 |     59700 |
| NW_024095983.1 | JAENSK010000538.1 |    184108 |
| NW_024095984.1 | JAENSK010000539.1 |    107179 |
| NW_024095985.1 | JAENSK010000540.1 |     70535 |
| NW_024095986.1 | JAENSK010000541.1 |     83855 |
| NW_024095987.1 | JAENSK010000542.1 |     62949 |
| NW_024095988.1 | JAENSK010000543.1 |     72665 |
| NW_024095989.1 | JAENSK010000544.1 |     68472 |
| NW_024095990.1 | JAENSK010000545.1 |     43858 |
| NW_024095991.1 | JAENSK010000546.1 |     65185 |
| NW_024095992.1 | JAENSK010000547.1 |    121826 |
| NW_024095998.1 | JAENSK010000565.1 |    172381 |
| NW_024096000.1 | JAENSK010000568.1 |     48159 |
| NW_024096002.1 | JAENSK010000571.1 |     56807 |
| NW_024096003.1 | JAENSK010000572.1 |     56774 |
| NW_024096004.1 | JAENSK010000573.1 |    121294 |
| NW_024096006.1 | JAENSK010000576.1 |     46453 |
| NW_024096008.1 | JAENSK010000579.1 |     76213 |
| NW_024096009.1 | JAENSK010000580.1 |    102453 |
| NW_024096010.1 | JAENSK010000581.1 |     51278 |
| NW_024096012.1 | JAENSK010000584.1 |    132137 |
| NW_024096013.1 | JAENSK010000585.1 |     82910 |
| NW_024096014.1 | JAENSK010000586.1 |     45339 |
| NW_024096015.1 | JAENSK010000587.1 |     37135 |
| NW_024096016.1 | JAENSK010000588.1 |     28217 |
| NW_024096017.1 | JAENSK010000589.1 |     27687 |
| NW_024096019.1 | JAENSK010000592.1 |     43833 |
| NW_024096020.1 | JAENSK010000593.1 |     37288 |
| NW_024096021.1 | JAENSK010000594.1 |     36282 |
| NW_024096022.1 | JAENSK010000595.1 |     35597 |
| NW_024096023.1 | JAENSK010000596.1 |     71264 |
| NW_024096024.1 | JAENSK010000597.1 |     35936 |
| NW_024096025.1 | JAENSK010000598.1 |     75927 |
| NW_024096026.1 | JAENSK010000599.1 |     54073 |
| NW_024096027.1 | JAENSK010000600.1 |     77924 |
| NW_024096028.1 | JAENSK010000601.1 |     91947 |
| NW_024096029.1 | JAENSK010000602.1 |     99652 |
| NW_024096030.1 | JAENSK010000603.1 |    128647 |
| NW_024096031.1 | JAENSK010000604.1 |     73711 |
| NW_024096032.1 | JAENSK010000605.1 |     50063 |
| NW_024096033.1 | JAENSK010000606.1 |     95042 |
| NW_024096034.1 | JAENSK010000607.1 |     94594 |
| NW_024096035.1 | JAENSK010000608.1 |     77453 |
| NW_024096036.1 | JAENSK010000609.1 |     73086 |
| NW_024096037.1 | JAENSK010000610.1 |     66990 |
| NW_024096038.1 | JAENSK010000611.1 |     64784 |
| NW_024096039.1 | JAENSK010000612.1 |     61262 |
| NW_024096040.1 | JAENSK010000613.1 |     60993 |
| NW_024096041.1 | JAENSK010000614.1 |     60148 |
| NW_024096042.1 | JAENSK010000615.1 |     58765 |
| NW_024096043.1 | JAENSK010000616.1 |     57327 |
| NW_024096044.1 | JAENSK010000617.1 |     57283 |
| NW_024096045.1 | JAENSK010000618.1 |     55004 |
| NW_024096046.1 | JAENSK010000619.1 |     51700 |
| NW_024096047.1 | JAENSK010000620.1 |     49878 |
| NW_024096048.1 | JAENSK010000621.1 |     49896 |
| NW_024096049.1 | JAENSK010000622.1 |     49236 |
| NW_024096050.1 | JAENSK010000623.1 |     48223 |
| NW_024096051.1 | JAENSK010000624.1 |     48023 |
| NW_024096052.1 | JAENSK010000625.1 |     47344 |
| NW_024096053.1 | JAENSK010000626.1 |     47336 |
| NW_024096054.1 | JAENSK010000627.1 |     45670 |
| NW_024096055.1 | JAENSK010000628.1 |     44737 |
| NW_024096056.1 | JAENSK010000629.1 |     44416 |
| NW_024096057.1 | JAENSK010000630.1 |     44091 |
| NW_024096058.1 | JAENSK010000631.1 |     43804 |
| NW_024096059.1 | JAENSK010000632.1 |     43447 |
| NW_024096060.1 | JAENSK010000633.1 |     41869 |
| NW_024096061.1 | JAENSK010000634.1 |     41187 |
| NW_024096062.1 | JAENSK010000635.1 |     40905 |
| NW_024096063.1 | JAENSK010000636.1 |     40485 |
| NW_024096064.1 | JAENSK010000637.1 |     38749 |
| NW_024096065.1 | JAENSK010000638.1 |     38267 |
| NW_024096066.1 | JAENSK010000639.1 |     38098 |
| NW_024096067.1 | JAENSK010000640.1 |     37156 |
| NW_024096068.1 | JAENSK010000641.1 |     36049 |
| NW_024096069.1 | JAENSK010000642.1 |     36169 |
| NW_024096070.1 | JAENSK010000643.1 |     34455 |
| NW_024096071.1 | JAENSK010000644.1 |     32761 |
| NW_024096072.1 | JAENSK010000645.1 |     32129 |
| NW_024096073.1 | JAENSK010000646.1 |     29996 |
| NW_024096074.1 | JAENSK010000647.1 |     29845 |
| NW_024096075.1 | JAENSK010000648.1 |     29612 |
| NW_024096076.1 | JAENSK010000649.1 |     27008 |
| NW_024096077.1 | JAENSK010000650.1 |     26690 |
| NW_024096078.1 | JAENSK010000651.1 |     26680 |
| NW_024096079.1 | JAENSK010000652.1 |     25600 |
| NW_024096080.1 | JAENSK010000653.1 |     25356 |
| NW_024096081.1 | JAENSK010000654.1 |     24872 |
| NW_024096082.1 | JAENSK010000655.1 |     24165 |
| NW_024096083.1 | JAENSK010000656.1 |     23651 |
| NW_024096084.1 | JAENSK010000657.1 |     22200 |
| NW_024096085.1 | JAENSK010000658.1 |     20719 |
| NW_024096086.1 | JAENSK010000659.1 |     20625 |
| NW_024096087.1 | JAENSK010000660.1 |     20391 |
| NW_024096088.1 | JAENSK010000661.1 |     20277 |
| NW_024096089.1 | JAENSK010000662.1 |     17176 |
| NW_024096090.1 | JAENSK010000663.1 |     16695 |
| NW_024096091.1 | JAENSK010000664.1 |     15631 |
| NW_024096092.1 | JAENSK010000665.1 |     13796 |
| NW_024096093.1 | JAENSK010000666.1 |      9587 |
| NW_024096094.1 | JAENSK010000667.1 |      9004 |
| NW_024096095.1 | JAENSK010000668.1 |      5394 |
| NW_024096096.1 | JAENSK010000669.1 |      4183 |
| NW_024096097.1 | JAENSK010000670.1 |      3676 |
| NW_024096098.1 | JAENSK010000671.1 |      3291 |
| NW_024096099.1 | JAENSK010000672.1 |      2948 |
| NW_024096100.1 | JAENSK010000673.1 |      2415 |
| NW_024096101.1 | JAENSK010000674.1 |      2044 |
| NW_024096102.1 | JAENSK010000675.1 |      1713 |
| NW_024096103.1 | JAENSK010000676.1 |      1437 |
| NC_053523.1    | MT                |     16784 |
| NW_024095939.1 | MU179258.1        |    236755 |
| NW_024095947.1 | MU179259.1        |    105159 |
| NW_024095948.1 | MU179260.1        |     99000 |
| NW_024095956.1 | MU179261.1        |    259507 |
| NW_024095959.1 | MU179262.1        |     83545 |
| NW_024095961.1 | MU179263.1        |    244274 |
| NW_024095962.1 | MU179264.1        |    135931 |
| NW_024095966.1 | MU179265.1        |     90962 |
| NW_024095977.1 | MU179266.1        |    179921 |
| NW_024095978.1 | MU179267.1        |     63726 |
| NW_024095982.1 | MU179268.1        |    454552 |
| NW_024095993.1 | MU179269.1        |    157377 |
| NW_024095994.1 | MU179270.1        |    139882 |
| NW_024095995.1 | MU179271.1        |     88251 |
| NW_024095996.1 | MU179272.1        |    447004 |
| NW_024095997.1 | MU179273.1        |    279492 |
| NW_024095999.1 | MU179274.1        |    219221 |
| NW_024096001.1 | MU179275.1        |    142519 |
| NW_024096005.1 | MU179276.1        |    145889 |
| NW_024096007.1 | MU179277.1        |    243023 |
| NW_024096011.1 | MU179278.1        |    239848 |
| NW_024096018.1 | MU179279.1        |     92785 |
| NC_052571.1    | W                 |   9109940 |
| NC_052572.1    | Z                 |  86044486 |

</sup>

</details>

The command used to translate contig numbers and produce the final VCF file is:

```
./vcf_rename_chr.sh   galGal7b.names.txt \
  cndb_liftover_galGal7b.vcf \
  > cndb_liftover_galGal7b_renamed.vcf
```

*[[back-to-top](#top)]*  

## Lift-over Results ##

The variants reported in each step were summarized and are shown in the next table. As expected, a number of variants did not make it from one build to the next, some because the target reference was not matching the variant ref (MismatchedRefAllele) and other because the reference region was absent in the target reference (NoTarget). 

However, the amount of rejected data remains relatively small and can be neglected (rem: a larger rejection would be indicative of a technical issue with the data like error in chromosome names or a wrong coordinate system).

The following table summaries the number of variants in each version of the VCF data

<details><summary>Click to show the table</summary>

<sup>

|      chr |  CNDB_gal4 | CNDB_gal6a | CNDB_gal7b |
|---------:|-----------:|-----------:|-----------:|
|     chr1 |  6.627.786 |  6.562.707 |  5.959.943 |
|     chr2 |  5.035.344 |  4.981.737 |  4.522.709 |
|     chr3 |  3.819.303 |  3.801.312 |  3.459.433 |
|     chr4 |  3.087.744 |  3.065.022 |  2.772.381 |
|     chr5 |  2.009.099 |  1.992.799 |  1.809.565 |
|     chr6 |  1.246.694 |  1.237.926 |  1.119.817 |
|     chr7 |  1.242.964 |  1.236.510 |  1.121.877 |
|     chr8 |    962.781 |    958.898 |    870.002 |
|     chr9 |    829.167 |    823.937 |    743.571 |
|    chr10 |    684.155 |    671.942 |    611.620 |
|    chr11 |    628.646 |    610.442 |    559.188 |
|    chr12 |    682.109 |    679.061 |    615.939 |
|    chr13 |    606.985 |    597.637 |    544.620 |
|    chr14 |    518.058 |    512.457 |    466.456 |
|    chr15 |    414.081 |    412.644 |    377.211 |
|    chr16 |     10.553 |     10.220 |      9.690 |
|    chr17 |    337.482 |    331.146 |    300.739 |
|    chr18 |    358.253 |    358.364 |    326.873 |
|    chr19 |    322.324 |    321.845 |    292.123 |
|    chr20 |    460.561 |    459.027 |    417.446 |
|    chr21 |    223.890 |    221.588 |    201.374 |
|    chr22 |    128.111 |    127.111 |    121.315 |
|    chr23 |    190.667 |    190.712 |    173.347 |
|    chr24 |    211.985 |    210.937 |    190.217 |
|    chr25 |     56.376 |     55.078 |     50.576 |
|    chr26 |    171.461 |    171.347 |    156.107 |
|    chr27 |    152.618 |    150.158 |    130.400 |
|    chr28 |    146.739 |    146.372 |    132.746 |
|    chr29 |            |            |            |
|    chr30 |            |            |          7 |
|    chr31 |            |         13 |          4 |
|    chr32 |         34 |            |            |
|    chr33 |            |         76 |         12 |
|    chr34 |            |            |         19 |
|    chr35 |            |            |            |
|    chr36 |            |            |            |
|    chr37 |            |            |            |
|    chr38 |            |            |            |
|    chr39 |            |            |          1 |
|     chrM |            |            |            |
|     chrW |     14.165 |     14.937 |     16.675 |
|     chrZ |  2.220.612 |  2.217.479 |  2.014.870 |
| -------- | ---------- | ---------- | ---------- |
|    Total | 25.370.674 | 25.175.816 | 22.857.579 |
| rejected |            |    267.630 |  3.043.998 |

</sup>

</details>

*[[back-to-top](#top)]*  

# Conclusion

This concludes this tutorial on how to lift-over variants from an old assembly build of _Gallus gallus_ to the most recent assembly.
This method does not pretend to be exact and was applied in order to benefit from this new VCF file: **cndb_liftover_galGal7b_renamed.vcf** in a new variant calling project performed with galGal7b as reference.

It can be noted that most of the failed lift-over indicate _MismatchedRefAllele_ as cause. This can be due to the improvement of the assembly as compared to the original galGal4 reference, making that a lot of **Alt** calls obtained with gallGal4 are now **Ref** alleles in the new assembly.

To test if the lift-over had an impact on the fraction of dbSNP calls in the CNDB data, we filtered and counted the calls with ann,otated dbSNP rsID in the different VCF files.

```
# dbsnp variant calls in the original galGal4 data
zgrep -v "^#" Global_chicken.GA_without.merge.raw.filter4_final_no3-cut.vcf.gz | \
  gawk 'BEGIN{FS="\t"; OFS="\t";novel=0; dbsnp=0}
  {$3=="." ? novel+=1 : dbsnp+=1;}
  END{print "novel:"novel"\ndbsnp:"dbsnp}'
novel:27851033
dbsnp:5549714
# 16.61% are known SNPs

# dbsnp variant calls in the galGal6a lift-over data
grep -v "^#" cndb_liftover_galGal6a.vcf | \
  gawk 'BEGIN{FS="\t"; OFS="\t";novel=0; dbsnp=0}
    {$3=="." ? novel+=1 : dbsnp+=1;}
    END{print "novel:"novel"\ndbsnp:"dbsnp}'
novel:27725476
dbsnp:5407641
# 16.32% are known SNPs

# dbsnp variant calls in the galGal7b lift-over data
grep -v "^#" cndb_liftover_galGal7b.vcf | \
  gawk 'BEGIN{FS="\t"; OFS="\t";novel=0; dbsnp=0}
    {$3=="." ? novel+=1 : dbsnp+=1;}
    END{print "novel:"novel"\ndbsnp:"dbsnp}'
novel:26914596
dbsnp:3174523
# 10.55% are known SNPs
```

The fraction of dbSNP calls in CNDB has been notably reduced by the second lift-over. These known SNPs can be used to recalibrate the future variant data as they come from a dataset unrelated to the dbSNP dataset used for basic recalibration (see GATK best practices) and are therefore likely to be true calls.

The subset of **3'174'523 known variants** was extracted to **cndb_liftover_galGal7b_renamed_dbSNP.vcf**

```
gawk 'BEGIN{FS="\t"; OFS="\t"}
  {if ($0~/^#/ || $3~/^rs/) print $0 }' cndb_liftover_galGal7b_renamed.vcf \
  > cndb_liftover_galGal7b_renamed_dbSNP.vcf
```

*[[back-to-top](#top)]*  


_last edit 2022-08-25_