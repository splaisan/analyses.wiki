(v1.0, 2018-07-31) - update v1.1, 2018-08-01

### Table of Contents

**[[Rationale](#rationale)]**

**[[Introduction](#introduction)]**

**[[Results](#results)]**

* **[[Mapping paired reads to the reference](#mapping)]**
* **[[Using the insert size (ISIZE) between paired reads to detect problematic regions](#isize)]**
* **[[Using NM tag counts to spot highly polymorphic regions](#nmdensity)]**
* **[[Extract chromosome discordant pairs from the BAM mappings](#discordant-pairs)]**

**[[Discussion](#discussion)]**

<hr>

# Rationale

Even the best reference genome may still have local issues due to the denovo assembly process. We try here to provide visuals and locus lists where the user should look closer to decide wether to believe the assembly or not in these places.

Where the reference genome has been built based on the merging of two or more haplotypes (polyploid sample but haploid reference), the apparent discrepancies between paired-reads and reference are due to the haploid assembly consensus.

By contrast where the differences are markedly over-represented, the reason could be the local compression of highly identical sequences into one consensus contig (CNV, repeats, genome duplication).

*[[back-to-top](#top)]*  

# Introduction

Several easy to access features can be looked at to identify assembly hot spots. We propose here three main features:

* **insert size very different from the average intra paired-read distance (isize)**. This may indicate that the reference is lacking a piece or that a wrong sequence has been inserted at this locus (this detection is obviously limited by the capacity of read pairs to span a region and is not likely to concern 10's of kb for classical Illumina paired-end libraries).
* **local very high density of mismatches between reads and the reference (NM)**. This is typical in regions of CNV or repeats where the polymorphism is concentrated on one consensus copy of the repeated sequence and leads to a high density of mismatches (not likely true in a real genome).
* **discordant read pairs** (left and right reads do not align to the same reference entity (chr, superscaffold...). These may be right when present at the edge of superscaffolds or contigs and suggest merging neighbour contigs (should have been done already during the de-novo assembly scaffolding step). By contrast, they may indicate assembly misplacement or scaffolding error when in the middle of a chromosome / contig.

*[[back-to-top](#top)]*  

# Results

We consider that the reader is experienced in command-line and can install the tools listed in this tutorial. When a tool is first used, the link to its main page is added for reference. The commands listed in this document were executed on a ubuntu machine but should remain largely similar on any unix flavour machine. Our server is rather high end but again command should mostly run on any machine with a minimum of 4G RAM per cpu.

**Tip:** We had the opportunity to analyse read-pairs with an insert size of 3kb which is quite unusual since most libraries have inserts of ~500bps. If you can choose, take the largest available insert size dataset for your genome.

**Tip:** When using IGV, first load a TDF track visible in full genome zoomed-out view. Using this tack, identify peaks of high coverage and open the corresponding chromosome to finally zoom-in and inspect the read (BAM) tracks. Opening several tracks together allows deciding what to make of the results. Additional parsing of the BAM at CLI allows for instance to identify which other chromosome were often mapped to by discordant read pairs (see last section).

*[[back-to-top](#top)]* 

## <a name="mapping">Mapping paired reads to the reference</a>

This step is required to obtain SAM/BAM mapping information about each read pair. We use **BWA mem** [https://github.com/lh3/bwa](https://github.com/lh3/bwa) and Illumina reads here but users may prefer other aligners. We did not use longer ONT or PacBio reads although NM and target discordance metrics may be relevant for longer reads too (please share your views on this).

```
thr=24; # I have 24 threads on my server
cmd="bwa mem -t ${thr} -M \
  -R '@RG\tID:my_sample\tLB:my_library\tPU:unkn-0.0\tPL:ILLUMINA\tSM:my_sample_name' \
  <path to>/bwa_index/my_reference first_in_pair.fastq.gz second_in_pair.fastq.gz \
  > my_raw-mappings.sam"
eval "$cmd" 2> bwa_error_log.txt; # I do that all the time
```

After mapping, lets count alignment flags with **samtools** [https://github.com/lh3/samtools](https://github.com/lh3/samtools)

```
samtools flagstat my_raw-mappings.sam \
  > my_raw-mappings_flagstat.txt
```

Here is an example of such flagstat output

```
> 371441722 + 0 in total (QC-passed reads + QC-failed reads)
> 8356998 + 0 secondary
> 0 + 0 supplementary
> 0 + 0 duplicates
> 362551001 + 0 mapped (97.61% : N/A)
> 363084724 + 0 paired in sequencing
> 181542362 + 0 read1
> 181542362 + 0 read2
> 308652148 + 0 properly paired (85.01% : N/A)
> 351582626 + 0 with itself and mate mapped
> 2611377 + 0 singletons (0.72% : N/A)
> 40171758 + 0 with mate mapped to a different chr
> 15680605 + 0 with mate mapped to a different chr (mapQ>=5)
```

One can see that the last line reports many reads with discordant chr. Such reads will be extracted later on and used to build a track.

### Remove optical duplicates

In general (variant analysis), I mark optical duplicate reads. Here I will simply delete them as we want to build tacks with coverage depth as value.

I use the Broad **Picard tools** [https://github.com/broadinstitute/picard](https://github.com/broadinstitute/picard) for this rather than **samtools**.

```
# MarkDuplicates requires read mappings to be sorted
java -jar $PICARD/picard.jar SortSam I=my_raw-mappings.sam \
  O=my_mappings_coordinate-sorted.bam \
  SO=coordinate \
  CREATE_INDEX=true \
  TMP_DIR=$(pwd) \
  MAX_RECORDS_IN_RAM=2000000

# mark duplicates and remove optical dups (!! only optical dups are removed)
java -jar $PICARD/picard.jar MarkDuplicates \
  I=my_mappings_coordinate-sorted.bam \
  O=my_mappings_coordinate-sorted_rmdup.bam \
  M=my_mappings_coordinate-sorted_rmdup_metrics.txt \
  REMOVE_SEQUENCING_DUPLICATES=true
```

### Run **Qualimap** 
[http://qualimap.bioinfo.cipf.es/](http://qualimap.bioinfo.cipf.es/) on the processed mappings

```
# compute QC
qualimap bamqc \
  -bam my_mappings_coordinate-sorted_rmdup.bam \
  -c \
  -outdir qualimap_results_my_mappings_coordinate-sorted_rmdup \
  -outformat HTML

# extract genome coverage info
(echo "Name        Length  Mapped bases    Mean coverage   Standard deviation"; \
  grep ">>>>>>> Coverage per contig" -A 10000 genome_results.txt | \
  sed -e '1,2d' | sed '/^$/d' | cut -f 2-6 | sort -k 4n,4r) \
  > genome_coverage_results.txt
```

As illustration, the first 4 data rows from my table

| Name       | Length   | Mapped bases | Mean coverage | Standard deviation |
|------------|----------|--------------|---------------|--------------------|
| chr1       | 35656778 | 1020289085   | 28.6142       | 284.3912           |
| chr2       | 42624177 | 1169921016   | 27.4474       | 210.3161           |
| chr3       | 58348913 | 1488299172   | 25.5069       | 120.8432           |
| chr4       | 64766027 | 1699430201   | 26.2395       | 79.4934            |
....

The average depth for this mapping experiment is close to 30x, however, contigs found later in the reference show much higher apparent coverage, revealing their repeated nature leading to reference compression. Such sequences will include centromer and telomer fragments among others. They can easily be filtered out of the *genome_coverage_results.txt* file

| Name       | Length   | Mapped bases | Mean coverage | Standard deviation |
|------------|----------|--------------|---------------|--------------------|
| Scaffold_1 | 31899,00 | 94086785     | 2949,52       | 4504,63            |
| Scaffold_2 | 27596    | 48729018     | 1765,80       | 3206,33            |
| Scaffold_3 | 18816    | 32949447     | 1751,14       | 2568,84            |

*[[back-to-top](#top)]*  

## <a name="isize">Using the insert size (ISIZE) between paired reads to detect problematic regions</a>

NB: The insert size of my library was **>3kb**, confirmed by the qualimap analysis but a number of regions show much smaller or larger insert sizes, likely pointing to assembly discordant spots. Filtering the mappings by the distance between the paired reads may identify these regions unless these shorter loci come from bad read pairs or multi-mapping reads.

The **isize** value is stored in the SAM in field $9). Based on the average value of 3kb in my library, all read pairs mapping with an **insert size less than 2000 or more than 6000** were used to create a subset BAM data-set used for **coverage analysis**.

```
# define limits for commands below
export min_isize=2000
export max_isize=6000
export read_len=100; # for this Illumina library
```

### create A BAM subset with deviant isizes

Keep SAM header and properly paired reads with isize less than min or more than max limits and save in SAM format

```
( samtools view -H my_raw-mappings.sam; \
  samtools view -f 0x02 my_raw-mappings.sam | \
  gawk -v min=${min_isize} -v max=${max_isize} 'BEGIN{FS="\t"; 
    OFS="\t"}{isize=($9>0)?$9:-$9; if (isize<min || isize>max) print $0}' \
  ) > isize-filtered-reads.sam

# sort by coordinate and produce indexed BAM
java -jar $PICARD/picard.jar SortSam I=isize-filtered-reads.sam \
  O=isize-filtered-reads_coordinate-sorted.bam \
  SO=coordinate \
  CREATE_INDEX=true \
  TMP_DIR=$(pwd)
```

*[[back-to-top](#top)]*  

### Create a footprint track for deviant isize pairs

Keep only properly paired-read footprints (tlen) and save in BED format using **BEDTools** [https://github.com/arq5x/bedtools2](https://github.com/arq5x/bedtools2). Consider only <min and >max and only for the read of a pair bearing the negative isize to avoid duplicates. Add isize for the end coordinate.

```
samtools view -f 0x02 my_raw-mappings.sam | \
  gawk -v min=${min_isize} -v max=${max_isize} \
    'BEGIN{FS="\t"; OFS="\t"}{if ($9<0){isize=0-$9; 
    if (isize<min || isize>max) print $3,$4,$4+isize,$1,$9}}' \
  > isize-filtered-reads_tlen.bed

# sort and merge data
bedtools sort -i isize-filtered-reads_tlen.bed \
  > sorted-isize-filtered-reads_tlen.bed

bedtools merge -i sorted-isize-filtered-reads_tlen.bed \
  > merged-sorted-isize-filtered-reads_tlen.bed
```

### Compute genome coverage using only deviant isize mappings from above

A faster loading **IGV** track is build using **igvtools** [https://software.broadinstitute.org/software/igv/download](https://software.broadinstitute.org/software/igv/download)

```
bedtools genomecov -ibam isize-filtered-reads_coordinate-sorted.bam \
  -bga -split \
  | gawk 'BEGIN{FS="\t"; OFS="\t"}{print $1,$2,$3,"isize-filtered_cvg",$4}'
  > genomecov_isize-filtered-reads_coverage.igv

# create a tdf version of the data for fast loading in IGV
# uses the 2column list of chromosome names and sizes 'reference.chrom.sizes'
igvtools toTDF -z 4 genomecov_isize-filtered-reads_coverage.igv \
  genomecov_isize-filtered-reads_coverage.tdf \
  reference.chrom.sizes
```

It is very likely that other data output can be produced to identify other isize features. The tracks above can easily be loaded in IGV for review or in other genome browsers (up to you !).

<img src="https://raw.githubusercontent.com/splaisan/analyses/master/pictures/isize_example.png?raw=true" alt="isize example" style="width: 300px;"/>

*[[back-to-top](#top)]*  

## <a name="nmdensity">Using NM tag counts to spot highly polymorphic regions</a>

Regions with excess of mismatches are likely mapping errors or assembly compression showing an erroneous polymorphic state. When these regions overlap with gene annotations, they may be responsible for errors and compression effects (eg. rDNA genes!).

The SAM accessory field NM reports the number of edits of every given read to reach the reference. It is of the form NM:i:X where X is the count of edits. We there count edits for all *rmdup-reads* in the mapping results then aggregate the results to find hot-spots far above the average mismatch density.

The information is retrieved from the BAM file using **bedtools bamtobed** [http://bedtools.readthedocs.io/en/latest/content/tools/bamtobed.html](http://bedtools.readthedocs.io/en/latest/content/tools/bamtobed.html).

```
bedtools bamtobed -i my_mappings_coordinate-sorted_rmdup.bam \
  -ed \
  > my_mappings_coordinate-sorted_rmdup-bam2bed-NM.bed
```

The results are for each read, one per line, when then merge these and add-up the counts in a sliding window of 100bps or 1kb using **bedtools map** [http://bedtools.readthedocs.io/en/latest/content/tools/map.html](http://bedtools.readthedocs.io/en/latest/content/tools/map.html).

```
# create genome window files in 100bps and 1kb bins
# uses the 2column list of chromosome names and sizes 'reference.chrom.sizes'
bedtools makewindows -g reference.chrom.sizes -w 100 > 100_bin.bed
bedtools makewindows -g reference.chrom.sizes -w 1000 > 1000_bin.bed

for width in 100 1000; do
  echo -e "scaffold\tstart\tend\tmin\tmax\tsum\tcount\tmean\tmedian" > NM_${width}b-density.bed
  bedtools map -c 5,5,5,5,5,5 \
    -o min,max,sum,count,mean,median \
    -a ${width}_bin.bed \
    -b my_mappings_coordinate-sorted_rmdup-bam2bed-NM.bed \
    >> NM_${width}b-density.bed
done
```

Tip: From the file above choose a column and create a BED file with its values.

<img src="https://raw.githubusercontent.com/splaisan/analyses/master/pictures/NM_median_example.png?raw=true" alt="NM example" style="width: 300px;"/>

*[[back-to-top](#top)]*  

## <a name="discordant-pairs">Extract chromosome discordant pairs from the BAM mappings</a>

We can extract discordant pairs with *-F 14* that gives reads that:

* are mapped
* have a mate that is mapped 
* but are not mapped in a proper pair

A min mapQ of 5 is added with *-q 5*

Finally, pairs on the same chromosome are excluded with awk (7th field is not '=')

```
samtools view -F 14 -q 5 -h my_mappings_coordinate-sorted_rmdup.bam \
    | awk '$7 !~ /=/' \
    | samtools view -Sb - \
    | samtools sort - \
    > map_2_diff_chroms.bam
```

This subset of read mapping data can be used to build a assembly-wide coverage depth track 'map_2_diff_chroms.igv' for chr-discordant pairs. When this coverage track shows peaks in the reference genome, such regions might be break-points in the assembly.

```
bedtools genomecov -ibam map_2_diff_chroms.bam \
  -bga -split \
  | gawk 'BEGIN{FS="\t"; OFS="\t"}{print $1,$2,$3,"map_2_diff_chroms",$4}' \
  > map_2_diff_chroms.igv

# create a tdf version of the data for fast loading in IGV
igvtools toTDF -z 4 map_2_diff_chroms.igv \
  map_2_diff_chroms.tdf \
  reference.chrom.sizes
```
After spotting a region of high read pair discordance using the **.tdf track**, select the coordinate range of interest and run a simple samtools command to sum the chromosome names for the second read in pair

<img src="https://raw.githubusercontent.com/splaisan/analyses/master/pictures/read_pair_discordance_example.png?raw=true" alt="read pair discordance" style="width: 300px;"/>

```
# one example
chr1="sq0001"
start1=20464237
end1=20465639

samtools view map_2_diff_chroms.bam ${chr1}:${start1}-${end1} \
  | cut -f 7 | sort | uniq -c | sort -k 1n,1r | head -20
  
 114051 sq0002
 100692 chr006008
  43126 sq0020
  27988 chr007027
  15225 chr007086
  13850 chr008356
  11002 chr006944
   6851 chr006958
   4996 sq0017
   4918 chr003730
   4538 sq0008
   3923 sq0009
   3821 sq0003
   2555 sq0011
   2095 sq0015
   2068 sq0019
   1351 sq0013
    784 sq0014
    647 sq0012
    375 sq0004
```

*[[back-to-top](#top)]*  

## Discussion

As seen above, **deviant ISIZE regions** and **high-density NM regions** do not necessarily co-localize. The first are due to structural inconsistency between the physical library (size of the gDNA fragments purified to produce the paired-end reads) and the measured space between reads of a pair after alignment. The second are the result of compression during de-novo assembly (repeated regions of very similar sequence merged into one prototype sequence showing many small differences with any short reads mapping to the region).

Although limited by the practical limit of insert size for paired-end libraries, we believe that these two measures allow the selection of problematic regions that deserve some attention during the process of reference genome finishing, especially when they map to gene regions coming from annotation workflows.

A final feature one can extract from paired end reads is detailed here. Similar to the ISIZE feature, regions of **high density of discordant read pairs** allow spotting loci where at least a part of the Illumina data does not agree with the collinearity of the de-novo assembly and suggest that such region might be misplaced or at least resembles another region(s) on a different chromosome or supercontig. Here again, such regions may be left as-is when not overlapping with genes but are important to review when they do.

*[[back-to-top](#top)]*  

<hr>

**Please let me know if you find typos or inconsistencies and of course suggest additional tracks using the Issue tracker above**

*&copy;Stephane Plaisance, VIB-Nucleomics Core*