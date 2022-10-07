<sub>_(last edit: 2022-10-04)_</sub>

### Table of Contents

**[[Aim](#aim)]**

**[[Resources](#resources)]**

* **[[Reference Data](#reference-data)]**

**[[Analysis & Results](#analysis--results)]**

* **[[Raw read data](#raw-read-data)]**

**[[Conclusion](#conclusion)]**

<hr>


## Aim

This tutorial reports the variant analysis of a **Gallus gallus** genome using paired-end reads and the GATK4 pipeline. 

''Note: The different steps of the process are largely inspired from existing web-resources and publications. We try to acknowledge them where appropriate but if you feel like a reference is missing, please let us know and it will be amended.''

We recommend reading the very well-made **[Guide-to-bacterial-genome-assembly](https://github.com/rrwick/Trycycler/wiki/Guide-to-bacterial-genome-assembly)** written by **[Ryan Wick](https://twitter.com/rrwick)** (also author of several excellent tools including _Filtlong_, _unicycler_, _bandage_, among others) 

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
awk -v OFS='\t' {'print $1,$2'} reference/GRCg7b.fa \
  > reference/GRCg7b.genome

# index the genome annotation file
gunzip -c reference/Gallus_gallus.bGalGal1.mat.broiler.GRCg7b.107.gff3.gz \
  > reference/GRCg7b.gff3

# recompress and index the variant file
gunzip reference/gallus_gallus.vcf.gz && \
  bgzip reference/gallus_gallus.vcf && \
  tabix -p vcf reference/gallus_gallus.vcf.gz

# create BWA index for mapping
bwa index -p GRCg7b GRCg7b.fa
```

These files will be used at later stages.

*[[back-to-top](#top)]*  

The first genome data comes from a chinese chicken sequencing project of an adult male chicken and was sequenced at a relatively low depth: [PRJNA786391](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA786391).

* [SRR17149558](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR17149558)

![](https://github.com/splaisan/analyses/blob/main/pictures/SRR17149558_data.png?raw=true)

Three additional datasets come from the SRA project on 234 Ethiopian chicken genomes: [PRJEB39275](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39275).

* [ERR4896287](https://trace.ncbi.nlm.nih.gov/Traces?run=ERR4896287)
* [ERR4452821](https://trace.ncbi.nlm.nih.gov/Traces?run=ERR4452821)
* [ERR4452825](https://trace.ncbi.nlm.nih.gov/Traces?run=ERR4452825)


![](https://github.com/splaisan/analyses/blob/main/pictures/ERR4896287_data.png?raw=true)
![](https://github.com/splaisan/analyses/blob/main/pictures/ERR4452821_data.png?raw=true)
![](https://github.com/splaisan/analyses/blob/main/pictures/ERR4452825_data.png?raw=true)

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

**150bp read count and raw coverage of the 4 samples**

| sample    | read1 count | read2 count | raw cvg |
|-----------|-------------|-------------|---------|
|SRR17149558|  24,582,495 |  24,582,495 | 6.1x    |
|ERR4452821 | 194,588,258 | 194,588,258 | 48x     |
|ERR4452825 | 101,792,539 | 101,792,539 | 25x     |
|ERR4896287 | 157,424,722 | 157,424,722 | 39x     |

**fastQC on the raw reads**

```
cd rawreads
mkdir -p fastqc_out

# run fastqc in parallel on 8 files
parallel -j 8 --plus "fastqc -o fastqc_out {}" ::: *.fastq.gz

# run multiqc on the fastqc results
multiqc -o multiqc_fastqc fastqc_out
```

![](https://github.com/splaisan/analyses/blob/main/pictures/chicken_variants_fastqc.png?raw=true)


### Mapping reads to the reference genome with BWA mem

paired reads were aligned to the reference genome using BWA (version )

```
workdir=$PWD

# multithreading, adapt to your cpu count
bwathr=84
samtoolsthr=24

reference_fa=reference/GRCg7b.fa
bwaidxfolder=reference/
bwaidx=GRCg7b

#############################################
# BWA mem MAP read pairs
#############################################

outfolder=${workdir}/bwa_mappings
mkdir -p ${outfolder}/chr_coverage

for reads_1 in rawreads/*_1.fastq.gz; do

reads_2=${reads_1%_1.fastq.gz}_2.fq.gz
samplename=$(basename ${reads_1%_1.fq.gz})

# map using BWA mem (only once)
if [ ! -f ${outfolder}/${samplename}_mapping_done ]; then
	echo "# mapping ${samplename} reads with BWA mem"
	RSTRING="'@RG\tID:"${samplename}"\tLB:"${samplename}"\tPU:Varia\tPL:Illumina\tSM:"${samplename}"'"
	cmd="bwa mem -t ${bwathr} -M \
	  -R ${RSTRING} \
	  ${bwaidxfolder}/${bwaidx} \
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

<hr>

*[[back-to-top](#top)]*  

## Conclusion

This concludes this overview of denovo assembly steps of a yeast genome.

This workflow can be easily adapted to support multiple samples as obtained from a typical Sequel-IIE run, which, if successful, can accommodate 8-12 barcoded yeast genomes.

*[[back-to-top](#top)]*  
