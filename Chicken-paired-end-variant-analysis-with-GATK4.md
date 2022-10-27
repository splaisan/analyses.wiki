<sub>_(last edit: 2022-10-27)_</sub>

### Table of Contents

**[[Aim](#aim)]**

**[[Resources](#resources)]**

* **[[Reference Data](#reference-data)]**

**[[Analysis & Results](#analysis--results)]**

* **[[Raw read data](#raw-read-data)]**

* **[[Mapping reads to the reference genome with BWA mem](#mapping-reads-to-the-reference-genome-with-bwa-mem)]**

* **[[QC of the read mappings](#qc-of-the-read-mappings)]**

* **[[elprep5 GATK pipeline](#elprep5-gatk4-pipeline)]**

* **[[Merge gVCF variant calls](#merge-gvcf-variant-calls)]**

* **[[Genotype merged calls](#genotype-merged-calls)]**

* **[[QC of merged calls with DISCVR-seq VariantQC](#qc-of-merged-calls-with-discvr-seq)]**

* **[[Phylogenetic distance between samples](phylogenetic-distance-between-samples)]**

* **[[Add filtering metrics with GATK4](#add-filtering-metrics-with-gatk4)]**

* **[[Annotate merged calls with SNPEff](#annotate-merged-calls-with-snpeff)]**


**[[Conclusion](#conclusion)]**

<hr>


## Aim

This tutorial reports the variant analysis of four **Gallus gallus** genomes (1.2GB reference) using 150bps Illumina paired-end reads and the GATK4 pipeline. We make here use of the **elprep5 pipeline to speedup the main GATK analysis core pipeline. 

''Note: The different steps of the process are largely inspired from existing web-resources and publications. We try to acknowledge them where appropriate but if you feel like a reference is missing, please let us know and it will be amended.''

For more information about GATK and this pipeline, please refer to the GATK best practice **[Germline short variant discovery (SNPs + Indels)](https://gatk.broadinstitute.org/hc/en-us/articles/360035535932-Germline-short-variant-discovery-SNPs-Indels-)**.

*[[back-to-top](#top)]* 

## Resources

''Note: The different steps of the process are largely inspired from existing web-resources and publications. We try to acknowledge them where appropriate but if you feel like a reference is missing, please let us know and it will be amended.''

*[[back-to-top](#top)]* 

### Reference data

A number of files were imported in order to perform variant analysis against the current chicken reference genome (Gallus gallus). We conventionally use **[Ensembl reference data](https://www.ensembl.org/Gallus_gallus/Info/Index)**.

(base URL: http://ftp.ensembl.org/pub/release-107/)
* genome: [GCF_000005845.2_ASM584v2_genomic.fna.gz](http://ftp.ensembl.org/pub/release-107/fasta/gallus_gallus/dna/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.dna.toplevel.fa.gz)
* annotations: [GCF_000005845.2_ASM584v2_genomic.gff.gz](http://ftp.ensembl.org/pub/release-107/gff3/gallus_gallus/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.107.gff3.gz)
* known variants: [gallus_gallus.vcf.gz](http://ftp.ensembl.org/pub/release-107/variation/vcf/gallus_gallus/gallus_gallus.vcf.gz)

```
mkdir -p reference

baseurl="http://ftp.ensembl.org/pub/release-107/"
wget -P reference ${baseurl}/fasta/gallus_gallus/dna/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.dna.toplevel.fa.gz
wget -P reference ${baseurl}/gff3/gallus_gallus/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.107.gff3.gz
wget -P reference ${baseurl}/variation/vcf/gallus_gallus/gallus_gallus.vcf.gz

# rename and index the reference genome
gunzip -c reference/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.dna.toplevel.fa.gz \
  > reference/GRCg7b.fa

samtools faidx reference/GRCg7b.fa

# add dictionary for GATK/Picard
java -jar $PICARD/picard.jar CreateSequenceDictionary \
      R=reference/GRCg7b.fa \
      O=reference/GRCg7b.dict

# add .genome file for IGV
awk -v OFS='\t' {'print $1,$2'} reference/GRCg7b.fa.fai \
  > reference/GRCg7b.genome

# split into multiple 100kb parts for parallel processing
# this is not good as it leads to interval breaking in the middle 
# of chromosomes or within genomic features which is a problem for later genotyping

## Warning was shown during CombineGVCFs run with this type of intervals:
##  CombineGVCFs - You have asked for an interval that cuts in the middle of one or more gVCF blocks. 
##  Please note that this will cause you to lose records that don't end within your interval.

# create 100kb intervals in BED format
#bedtools makewindows -g reference/GRCg7b.genome -w 100000 \
#  > reference/GRCg7b_1OOk_windows.bed

#mkdir -p reference/bed_parts
#split -n l/40 \
#  -d \
#  reference/GRCg7b_1OOk_windows.bed \
#  reference/bed_parts/list_

# ==> we instead chose to split the genome into individual chromosomes
# by doing so, longer chromosomes will take longer to be analyzed
# but at least no feature break will be observed

# create multiple BED3 part files from .genome, one per chromosome
genome=reference/GRCg7b.genome
mkdir -p reference/bed_parts
gawk 'BEGIN{FS="\t"; OFS="\t"}
  {ofile=sprintf("reference/bed_parts/%s.bed", $1); print $1,0,$2 > ofile}' \
  ${genome}

# convert BED3 windows to corresponding IntervalLists
mkdir -p reference/IntervalLists
dict=reference/GRCg7b.dict
parallel --plus -j 8 \
  "java -jar $PICARD/picard.jar BedToIntervalList \
    I={} \
    O=reference/IntervalLists/{/.}.interval_list \
    SD=${dict}" \
  ::: reference/bed_parts/*

# decompress the genome annotation file
gunzip -c reference/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.107.gff3.gz \
  > reference/GRCg7b.gff3

# recompress and index the variant file
gunzip reference/gallus_gallus.vcf.gz && \
  bgzip reference/gallus_gallus.vcf && \
  tabix -p vcf reference/gallus_gallus.vcf.gz

# create subsets of SNP only and all other types = INDELS
java -jar $GATK/gatk.jar \
	SelectVariants \
	-V reference/gallus_gallus.vcf.gz \
	-O reference/gallus_gallus.SNP.vcf.gz \
	--select-type-to-include SNP

java -jar $GATK/gatk.jar \
	SelectVariants \
	-V reference/gallus_gallus.vcf.gz \
	-O reference/gallus_gallus.INDELS.vcf.gz \
	--select-type-to-exclude SNP

# create BWA index for mapping
bwa index -p GRCg7b GRCg7b.fa
```

These files will be used at later stages.

*[[back-to-top](#top)]*  

The first genome data comes from a chinese chicken Illumina HiSeq 1500 sequencing project of an adult male chicken and was sequenced at a relatively low depth: [PRJNA786391](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA786391).

* [SRR17149558](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR17149558)

![](https://github.com/splaisan/analyses/blob/main/pictures/SRR17149558_data.png?raw=true)

Three additional 3 HiSeq X Ten datasets come from the SRA project on 234 Ethiopian chicken genomes: [PRJEB39275](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39275).

* [ERR4896287](https://trace.ncbi.nlm.nih.gov/Traces?run=ERR4896287)
* [ERR4452821](https://trace.ncbi.nlm.nih.gov/Traces?run=ERR4452821)
* [ERR4452825](https://trace.ncbi.nlm.nih.gov/Traces?run=ERR4452825)

![](https://github.com/splaisan/analyses/blob/main/pictures/ERR4896287_data.png?raw=true)
![](https://github.com/splaisan/analyses/blob/main/pictures/ERR4452821_data.png?raw=true)
![](https://github.com/splaisan/analyses/blob/main/pictures/ERR4452825_data.png?raw=true)

*[[back-to-top](#top)]* 

The read data was downloaded from the SRA with the following code and sra-tools version 3.0.0

```
# sra_tools installed with conda
mkdir -p sra rawreads
thr=16

# fetch SRA formatted data
for sraid in SRR17149558 ERR4896287 ERR4452825 ERR4452821; do
prefetch --max-size 30G -O sra ${sraid}

# convert to paired fastq
fasterq-dump -e ${thr} -O rawreads -S sra/${sraid}/${sraid}.sra

done

# compress with 64 threads to reduce sizes
parallel -j 8 --plus bgzip -@ 8 {} ::: rawreads/*.fastq
```

**fastQC on the raw reads**

```
cd rawreads
mkdir -p fastqc_out

# run fastqc in parallel on 8 files
parallel -j 8 --plus "fastqc -o fastqc_out {}" ::: *.fastq.gz

# run multiqc on the fastqc results
multiqc -i "fastqc results" -o multiqc_fastqc fastqc_out
```

| Sample Name   | % Dups | % GC | M Seqs |raw-cvg|
|---------------|--------|------|--------|-------|
| ERR4452821_1  |  8.8%  |  42% |  97.3  |       |
| ERR4452821_2  |  7.1%  |  43% |  97.3  | 48x   |
| ERR4452825_1  |  20.4% |  41% |  101.8 |       |
| ERR4452825_2  |  16.2% |  43% |  101.8 | 25x   |
| ERR4896287_1  |  7.0%  |  43% |  157.4 |       |
| ERR4896287_2  |  6.5%  |  44% |  157.4 | 39x   |
| SRR17149558_1 |  4.8%  |  43% |  24.6  |       |      
| SRR17149558_2 |  6.1%  |  43% |  24.6  |  6.1x |

![](https://github.com/splaisan/analyses/blob/main/pictures/chicken_variants_fastqc.png?raw=true)

*[[back-to-top](#top)]* 

### Mapping reads to the reference genome with BWA mem

Paired reads were aligned to the reference genome using BWA (version 0.7.17-r1188).

```
workdir=$PWD

# multithreading, adapt to your cpu count
bwathr=84
samtoolsthr=24

reference_fa=reference/GRCg7b.fa
bwaidx=reference/GRCg7b

# BWA mem MAP read pairs

outfolder=${workdir}/bwa_mappings
mkdir -p ${outfolder}

for reads_1 in rawreads/*_1.fastq.gz; do

reads_2=${reads_1%_1.fastq.gz}_2.fastq.gz
samplename=$(basename ${reads_1%_1.fastq.gz})

# map using BWA mem (only once)
if [ ! -f ${outfolder}/${samplename}_mapping_done ]; then
	echo "# mapping ${samplename} reads with BWA mem"
	RSTRING="'@RG\tID:"${samplename}"\tLB:"${samplename}"\tPU:Varia\tPL:Illumina\tSM:"${samplename}"'"
	cmd="bwa mem -t ${bwathr} -M \
	  -R ${RSTRING} \
	  ${bwaidx} \
	  ${reads_1} \
	  ${reads_2} \
	    | samtools view -b - -o ${outfolder}/${samplename}_rawmappings.bam"
	echo "# ${cmd}"
	eval ${cmd}

	# get flagstats
	# then flag record that mapping was done for next run
	samtools flagstat -@ ${samtoolsthr} \
		${outfolder}/${samplename}_rawmappings.bam \
		> ${outfolder}/${samplename}_rawmappings_flagstats.txt && \
		  touch ${outfolder}/${samplename}_mapping_done
		  
else
	echo "# BWA mapping already done for ${samplename}"
fi

done
```

*[[back-to-top](#top)]* 

### QC of the read mappings

After mapping, basic metrics were obtained using _samtools flagstat_ (samtools version 1.16.1) and plotted using _multiQC_, showing good sequencing quality.


```
# run from conda
multiqc -i "BWA mem mappings" -o bwa_mappings/multiqc_bwa_mappings bwa_mappings
```

![](https://github.com/splaisan/analyses/blob/main/pictures/chicken_bwamapping_multiqc.png?raw=true)

Additional QC was done after sorting the mappings and computing genome coverage for each reference chromosome with _samtools coverage_.

```
cd bwa_mappings

# sort mappings and index
thr=20
maxmem="10G"
parallel --plus \
  -j 4 \
  "samtools sort \
     -@ ${thr} \
     -m ${maxmem} \
     --write-index \
     {} \
     > {= s:.*/::; s:_rawmappings.bam:_srt.bam: =}" \
  ::: *_rawmappings.bam

# delete rawmappings
rm *_rawmappings.bam

# compute coverage
parallel --plus \
  -j 4 \
  "samtools coverage {} -o {.}_cvg.txt" \
  ::: *_srt.bam 
```

**Coverage plots**

Coverage data was used to produce the next plot summarizing the four genomes.

```
library("readr")
library("ggplot2")

# plot coverage overlay from all genomes
# bwa_mappings/*_coverage.txt

sample.list <- list.files("bwa_mappings", pattern="*_cvg.txt")

data <- data.frame(sample=character(), 
                   rname=character(), startpos=numeric(), endpos=numeric(),
                   numreads=numeric(), covbases=numeric(), coverage=numeric(),
                   meandepth=numeric(), meanbaseq=numeric(), meanmapq=numeric()
                   )

for (smpl in sample.list) {
  
  dat <- read_delim(paste("bwa_mappings", smpl, sep="/"), 
    delim = "\t", escape_double = FALSE, 
    trim_ws = TRUE,
    show_col_types = FALSE)
  
  # restrict to main chromosomes
  dat <- dat[1:41,]
  
  # remove # in col name
  colnames(dat) <- gsub("#","", colnames(dat))
  
  # add column for sample name
  dat$sample <- rep(gsub("_srt_coverage.txt", "", smpl), nrow(dat))

  # add data.frame to data
  data <- rbind(data, dat)
  }

# convert chr to factor to display chr1 on top
data$rname <- factor(data$rname, levels=rev(unique(data$rname)))

# plot
png(filename="pictures/chicken_mapping_coverage.png", width=500, height=400)
ggplot(data, aes(rname, meandepth)) + 
  geom_boxplot() +
  coord_flip() +
  geom_jitter(aes(colour = sample), shape=16, cex=0.75, position=position_jitter(0.2)) + 
  guides(color = guide_legend(override.aes = list(size = 5)))
null <- dev.off()
```

![](https://github.com/splaisan/analyses/blob/main/pictures/chicken_mapping_coverage.png?raw=true)

*[[back-to-top](#top)]*

### Elprep5 GATK4 pipeline

The resulting BAM files were fed to the GATK Best Practice workflow ([Poplin et al, 2017](https://doi.org/10.1101/201178)).

In order to accelerate the analysis, the **elprep5** tool (version 5.1.3) ([Herzeel et al, 2021](https://doi.org/10.1371/journal.pone.0244471)) was used rather than the native Java GATK applications. _Elprep_ produced genomic-VCF data which can be further merged and converted to VCF.

```
# running from conda env

# IO
workdir=$PWD
mkdir -p tmpfiles elprep logs

################################
# prepare elprep reference files

# ori data
reffa=reference/GRCg7b.fa
dbsnpvcf=reference/gallus_gallus.vcf.gz

# elprep versions
ref=reference/GRCg7b.elfasta
dbsnp=reference/gallus_gallus.elsites

# convert reference to elprep format (do once)
elprep fasta-to-elfasta ${reffa} ${ref} --log-path ${workdir}/elprep

# convert dbsnp to elprep format (do once)
elprep vcf-to-elsites ${dbsnpvcf} ${dbsnp} --log-path ${workdir}/elprep

################
# other settings

# threads for parallel computing
thr=84

# adapt distance for Novaseq
# pixeldist=2500

# adapt distance for HiSeq X and HiSeq 4000
pixeldist=250

# adapt distance for non-patterned devices
# pixeldist=100

##########
# run loop
for inbam in bwa_mappings/*_rawmappings.bam; do

pfx=$(basename ${inbam%_rawmappings.bam})
outbam=${workdir}/elprep/${pfx}_elprep_mappings.bam

# run each only on,ce (in case the script is restarted)
if [ ! -f ${workdir}/elprep/elprep_${pfx}_done ]; then

echo "# processing ${pfx} mappings"

elprep filter ${inbam} ${outbam} \
  --filter-unmapped-reads \
  --optical-duplicates-pixel-distance ${pixeldist} \
  --mark-duplicates \
  --mark-optical-duplicates ${workdir}/elprep/${pfx}.output.metrics \
  --sorting-order coordinate \
  --bqsr ${workdir}/elprep/${pfx}_bqsr.output.recal \
  --quantize-levels 16 \
  --known-sites ${dbsnp} \
  --reference ${ref}  \
  --haplotypecaller ${workdir}/elprep/${pfx}.g.vcf.gz \
  --reference-confidence GVCF \
  --nr-of-threads ${thr} \
  --timed \
  --log-path ${workdir}/elprep &&
  touch ${workdir}/elprep/elprep_${pfx}_done

fi

done
```

*[[back-to-top](#top)]*

### Merge gVCF variant calls

The g.VCF calls obtained from each genome need to be merged and genotyped using two GATK commands.
This is normally a single thread process fo reach command and it takes a lot of time to complete. It is however possible to parallelize this process by running a number or concurrent jobs, each focusing on a separate chromosome. 

Note: Splitting the genome into equal parts would seem a better option since chromosomes are of different sizes but is not practical as genotyping pieces of chromosomes creates issues at the break points. We therefore split the genome in chromosomes instead, some of which are large and other are very short contigs which will execute much faster.

To do so, we produced in the Reference section 214 IntervalLists that can now come into play in the following commands.

```
workdir=$PWD
# create tmp folder
mkdir -p ${workdir}/tmpfiles

# how much RAM can java use? - set these to less than your available RAM!
javaopts="-Xms24g -Xmx24g"

# references (with .fai and .tbi indexes)
reference_fa=reference/GRCg7b.fa
dbsnp=reference/gallus_gallus.vcf.gz

infolder=elprep

# || add index to g.VCF files generated by elprep
thr=16
parallel --plus -j ${thr} "java ${javaopts} -jar $GATK/gatk.jar \
  IndexFeatureFile \
  -I {}" ::: ${infolder}/*.g.vcf.gz

outfolder=gatk_variants
mkdir -p ${outfolder}/subsets

# convert to multi-VCF (merge samples)
# create a sorted list of all individual gVCF files with '-V' in front of each file
gvcflist=$(ls ${infolder}/*.g.vcf.gz \
  | sort -k 1V,1 \
  | gawk -v arg="-V " 'BEGIN{FS="\t"; OFS=" "}{printf "%s%s ",arg, $1}')

# extract list-item number: {= s:.*/list_::, s:.interval_list::, =}

thr=24

time parallel --plus -j ${thr} \
  "java ${javaopts} -jar $GATK/gatk.jar \
	CombineGVCFs \
	-R ${reference_fa} \
        -L {} \
	${gvcflist} \
	-O ${outfolder}/subsets/combined_{= s:.*/::, s:.interval_list::, =}.g.vcf.gz \
	--tmp-dir tmpfiles/" \
  ::: reference/IntervalLists/*.interval_list

# keep per chromosome merged multi-genome files for genotyping
```

*[[back-to-top](#top)]*

### Genotype merged calls

```
# Genotype (multi-)gVCF to (multi-)VCF and add dbSNP IDs
# https://software.broadinstitute.org/gatk/documentation/article?id=11813

# how much RAM can java use? - set these to less than your available RAM!
javaopts="-Xms24g -Xmx24g"

outfolder=gatk_variants

thr=24

# create a sorted list of all multigenome merged gVCF files from former step
# list-item number: {= s:.*/combined_::, s:.g.vcf.gz::, =}
# list-item number: {= s:.*/combined_::, s:.g.vcf.gz::, =}

time parallel --plus -j ${thr} \
  "java ${javaopts} -jar $GATK/gatk.jar \
	GenotypeGVCFs \
	--reference ${reference_fa} \
        -L reference/IntervalLists/{= s:.*/combined_::, s:.g.vcf.gz::, =}.interval_list \
	--variant ${outfolder}/subsets/combined_{= s:.*/combined_::, s:.g.vcf.gz::, =}.g.vcf.gz \
	--output ${outfolder}/subsets/combined_{= s:.*/combined_::, s:.g.vcf.gz::, =}.vcf.gz \
	--dbsnp ${dbsnp} \
	--use-new-qual-calculator \
	--tmp-dir tmpfiles/" ::: ${outfolder}/subsets/combined_*.g.vcf.gz

# concat multi-genome single-chr VCF files into one final file
# create a sorted list of separate VCF files from above 
ls ${outfolder}/subsets/*[^g].vcf.gz \
  | sort -k 1V,1 \
  > ${outfolder}/subsets/vcf_list

# concat all 214 VCF chromosome files into one final VCF database
bcftools concat \
  --file-list ${outfolder}/subsets/vcf_list \
  -O z \
  -o ${outfolder}/merged.4.vcf.gz \
  --threads ${thr} && \
  tabix -p vcf ${outfolder}/merged.4.vcf.gz
```

*[[back-to-top](#top)]* 

### QC of merged calls with DISCVR-seq VariantQC

QC of the filtered variants was performed using **VariantQC** [DISCVR-seq Toolkit v1.3.19](https://github.com/BimberLab/DISCVRSeq).

```
# DISCVRSeq VariantQC (requires java8 provided b y a conda env)
conda activate java8

reference_fa=reference/GRCg7b.fa
javaopts="-Xms24g -Xmx24g"

outfolder=gatk_variants

java ${javaopts} -jar $BIOTOOLS/DISCVRSeq/DISCVRseq.jar VariantQC \
  -V ${outfolder}/merged.4.vcf.gz \
  -R ${reference_fa} \
  -O ${outfolder}/VariantQC_merged.4.vcf.html

conda deactivate
```
The resulting report, based on multiQC (html format), contains a lot of information not reproduced here; We onlyshow the variant type distribution across the four samples. The plot shows that the coverage depth of the fourth sample (SRR17149558) does not allow detection of as many variants as for the other three datasets.

Note: It is generally recommended to sequence diploid genomes at 2x20x depth to have enough data for good variant calls (more than 40x depth is therefore a good target).

![](https://github.com/splaisan/analyses/blob/main/pictures/chicken_variant_type17_plot.png?raw=true)

*[[back-to-top](#top)]* 

### Phylogenetic distance between samples

The SNP calls were used to build a phylogenetic tree using **[vcf2phylip](https://github.com/edgardomortiz/vcf2phylip)** and further analyzed with **[IQ-TREE](http://www.iqtree.org/)**. The vcf2phylip analysis was done with the -r option to produce arbitrary alt base at multi-allelic loci. A min number of 18 genotypes was required for the analysis (out of 18). IQ-TREE was run in automatic mode and determined the best fit by trying a large number of candidate models. The final tree file was fed to **[TreeViewer](https://treeviewer.org/)** to produce an _unrooted tree_.

```
# compute phylip matrix with fully-genotyped calls (18 samples)
# randomly assign IUPAC calls for multiallelic loci
# https://github.com/edgardomortiz/vcf2phylip

outfolder=gatk_variants

python $BIOTOOLS/bin/vcf2phylip.py \
  -i ${outfolder}/merged.4.vcf.gz \
  -m 18 \
  -r \
  --output-folder ${outfolder}/vcf2phylip_no-iupac_out

# Total of genotypes processed: 13873734
# Genotypes excluded because they exceeded the amount of missing data allowed: 1140009
# Genotypes that passed missing data filter but were excluded for being MNPs: 1430165
# SNPs that passed the filters: 11303560

# create tree file with iqtree2
# https://github.com/iqtree/iqtree2
# IQ-TREE multicore version 2.2.0.8 COVID-edition for Linux 64-bit built Oct  4 2022
cd ${outfolder}/vcf2phylip_no-iupac_out

maxmem="380G"

iqtree2 -st DNA \
  -s merged.4.min4.phy \
  -T AUTO \
  -mem ${maxmem}

# see log file for details

# return to base
cd ../../
```

Best-fit model: TVM+F chosen according to BIC

![](https://github.com/splaisan/analyses/blob/main/pictures/vcf2phylip_tree.png?raw=true)

*[[back-to-top](#top)]* 

### Add filtering metrics with GATK4

GATK4 allows adding QC metrics to the data that can later be used to isolate subset of calls of expected higher quality. 

Note: For human, this VQSR (recalibration) step is eased by the large amount of known human variants obtained in large panels and reported in dbSNP. For the chicken, we only have one source of known variants obtained from ensembl and used next. We perform here manual recalibration only and do not explore the full capabilities of GATK4 kin this respect.

The extra annotations include:

* presence of more than 3 calls in a window of 10bps (indicative of mapping issues and significant differences between subjects and reference)
* low local basecall quality at the variant position
* weak mapping quality at the variant position

**[read more from the GATK documentation](https://gatk.broadinstitute.org/hc/en-us/articles/360035890471-Hard-filtering-germline-short-variants)**

```
infolder=gatk_variants

outfolder=gatk_variants_hard-filtering
mkdir -p ${outfolder}

javaopts="-Xms24g -Xmx24g"

###########################################
# 1) hard-Filter SNPs on multiple metrics
###########################################

# produces a VCF with records with SNP-type variants only.
java ${javaopts} -jar $GATK/gatk.jar \
  SelectVariants \
  -V ${infolder}/merged.4.vcf.gz \
  -O ${outfolder}/merged.4.snp.vcf.gz \
  --select-type-to-include SNP

threshold=54.69

java ${javaopts} -jar $GATK/gatk.jar \
  VariantFiltration \
  -V ${outfolder}/merged.4.snp.vcf.gz \
  -O ${outfolder}/merged.4.snp.filtered.vcf.gz \
  --filter "QD < 2.0" --filter-name "QD2" \
  --filter "QUAL < 30.0" --filter-name "QUAL30" \
  --filter "SOR > 3.0" --filter-name "SOR3" \
  --filter "FS > 60.0" --filter-name "FS60" \
  --filter "MQ < 40.0" --filter-name "MQ40" \
  --filter-expression "ExcessHet > ${threshold}" --filter-name "ExcessHet" \
  --cluster-size 3 \
  --cluster-window-size 10

# not applicable to chicken data
#  --filter "ReadPosRankSum < -8.0" --filter-name "ReadPosRankSum-8" \
#  --filter "MQRankSum < -12.5" --filter-name "MQRankSum-12.5" \

######################################################
# 2) hard-Filter INDELs and MIXED on multiple metrics
######################################################

# produces a VCF with records with INDEL-type variants only.
java ${javaopts} -jar $GATK/gatk.jar \
  SelectVariants \
  -V ${infolder}/merged.4.vcf.gz \
  -O ${outfolder}/merged.4.indel.vcf.gz \
  --select-type-to-exclude SNP

threshold=54.69

java ${javaopts} -jar $GATK/gatk.jar \
  VariantFiltration \
  -V ${outfolder}/merged.4.indel.vcf.gz \
  -O ${outfolder}/merged.4.indel.filtered.vcf.gz \
  --filter "QD < 2.0" --filter-name "QD2" \
  --filter "QUAL < 30.0" --filter-name "QUAL30" \
  --filter "FS > 200.0" --filter-name "FS200" \
  --filter-expression "ExcessHet > ${threshold}" --filter-name "ExcessHet" \
  --cluster-size 3 \
  --cluster-window-size 10
	
# not applicable to chicken data
#  --filter "ReadPosRankSum < -20.0" --filter-name "ReadPosRankSum-20"

###########################################
## 3) merge SNP and Indel filtered calls	
###########################################

# references (with .fai and .tbi indexes)
reference_fa=reference/GRCg7b.fa
javaopts="-Xms24g -Xmx24g"

# combine both filtered into one file using GATK
java ${javaopts} -jar $GATK/gatk.jar \
	MergeVcfs \
	-I ${outfolder}/merged.4.snp.filtered.vcf.gz \
	-I ${outfolder}/merged.4.indel.filtered.vcf.gz \
	-R ${reference_fa} \
	-O ${outfolder}/merged.4.snp.indel.filtered.vcf.gz
```

*[[back-to-top](#top)]* 

### Annotate merged calls with SNPEff

**SNPEff** documentation can be found at https://pcingola.github.io/SnpEff/. This java suite is able to filter, annotate and extract info from VCF data very efficiently and is relatively easy to use.

We used here SnpEff version 5.1 with a custom built chicken GRCg7b build 107 database made from the current ensembl assembly files as described **[in the SNPEff documentation](https://pcingola.github.io/SnpEff/se_build_db/)**.

```
infolder=gatk_variants_hard-filtering
outfolder="snpeff_annotation"
mkdir -p ${outfolder}

# install SNPEff from https://pcingola.github.io/SnpEff/
# edit snpeff.config to point to the latest reference by adding a text block
## GRCg7b 107
#GRCg7b.107.genome : Gallus_gallus
#GRCg7b.107.reference : ftp://ftp.ensembl.org/pub/release-107/gtf/
#GRCg7b.107.MT.codonTable : Vertebrate_Mitochondrial
#GRCg7b.107.retrieval_date : 2022-10-10
#
# build snpedff DB with
# java ${javaopts} -jar $SNPEFF/snpEff.jar build -gtf22 -v GRCg7b.107 -noCheckProtein 2>&1 | tee GRCg7b.107.build

javaopts="-Xms24g -Xmx24g"
build="GRCg7b.107"

java ${javaopts} -jar $SNPEFF/snpEff.jar \
	-htmlStats ${outfolder}/gatk_hardfiltering_snpEff_summary.html \
	${build} \
	-nodownload \
	${infolder}/merged.4.snp.indel.filtered.vcf.gz | \
	bgzip -c > ${outfolder}/merged_4_snpeff.vcf.gz && \
	tabix -p vcf ${outfolder}/merged_4_snpeff.vcf.gz

# add variant type with SnpSift
java ${javaopts} -jar $SNPEFF/SnpSift.jar varType \
	${outfolder}/merged_4_snpeff.vcf.gz \
	bgzip -c > ${outfolder}/merged_4_snpeff_type.vcf.gz && \
	tabix -p vcf ${outfolder}/merged_4_snpeff_type.vcf.gz
```

This tutorial  ends here with the generation of a richly annotated VCF file

At this point, the analyst should perform targeted filtering and selection of candidate variants based on sample composition and confidence on the calls.

Additional SnpEff commands allow adding more annotations or filtering the data based on multiple criteria.

Finally, SnpSift allows extracting selected fields from the VCF and bring this data into any kind of database system or even *MS-Excel* for the adventurous.

An alternative to SnpSift text export could be creating a SQL database from the VCF data and mine it with SQL queries, as illustrated in **[VCFdbR](https://github.com/tkoomar/VCFdbR)**. You may also consider the **[cutevariant](https://github.com/labsquare/cutevariant)** standalone (windows) solution published in **[Schutz et al. 2021](https://doi.org/10.1093/bioadv/vbab028)**

Additional genetics tools will allow defining and mining cohorts or computing additional metrics that can be of help to identify causative variants and are not discussed here.

*[[back-to-top](#top)]* 

<hr>

## Conclusion

This workflow can be easily adapted to support a large number of samples multiplexed in a single Illumina run.

We used here an improved pipeline for the initial steps of the GATK workflow (using elprep5).

When possible, we also made use of parallel commands to speed up some of the later lengthy steps.

Finally, we used the popular and very efficient SnpEFF toolbox to 'decorate' the obtained multi-genome VCF file.

A next logical step to this work would be to wrap the pipeline into a Snakemake or NextFlow pipeline in order to make it more reusable. The recently published **[grenepipe](https://github.com/moiexpositoalonsolab/grenepipe)** SnakeMake analysis workflow for variant analysis and may be a good alternative to this tutorial and was published by **[Czech and Exposito-Alonso, 2022](https://doi.org/10.1093/bioinformatics/btac600)**.



Please report any inconsistencies and propose improvements to this tutorial if you have any by mailing to <a href="mailto:nucleomics.bioinformatics@vib.be?subject=about Chicken paired end variant analysis with GATK4!&body=please describe your issue here">us</a>

*[[back-to-top](#top)]*  
