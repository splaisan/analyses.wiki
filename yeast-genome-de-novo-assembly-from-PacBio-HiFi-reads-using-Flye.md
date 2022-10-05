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

In order to compare the obtained assembly to the **[Saccharomyces cerevisiae s288c](http://www.ensembl.org/Saccharomyces_cerevisiae/Info/Index)** reference genome, both sequence and annotations were obtained for the subject from the EnsEMBL site.

(base URL: http://ftp.ensembl.org/pub/)
* genome: current_fasta/saccharomyces_cerevisiae/dna/Saccharomyces_cerevisiae.R64-1-1.dna.toplevel.fa.gz
* proteins: current_fasta/saccharomyces_cerevisiae/pep/Saccharomyces_cerevisiae.R64-1-1.pep.all.fa.gz
* annotations: current_gff3/saccharomyces_cerevisiae/Saccharomyces_cerevisiae.R64-1-1.107.gff3.gz
* known variants: current_variation/vcf/saccharomyces_cerevisiae/saccharomyces_cerevisiae.vcf.gz

```
mkdir -p reference
baseurl="http://ftp.ensembl.org/pub/"
wget -P reference ${baseurl}/current_fasta/saccharomyces_cerevisiae/dna/Saccharomyces_cerevisiae.R64-1-1.dna.toplevel.fa.gz
wget -P reference ${baseurl}/current_fasta/saccharomyces_cerevisiae/pep/Saccharomyces_cerevisiae.R64-1-1.pep.all.fa.gz
wget -P reference ${baseurl}/current_gff3/saccharomyces_cerevisiae/Saccharomyces_cerevisiae.R64-1-1.107.gff3.gz
wget -P reference ${baseurl}/current_variation/vcf/saccharomyces_cerevisiae/saccharomyces_cerevisiae.vcf.gz
```

The NCBI data for yeast can be preferred and is found the following location.

(base URL: https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/146/045/GCF_000146045.2_R64/)
* genome: GCF_000146045.2_R64_genomic.fna.gz
* proteins: GCF_000146045.2_R64_protein.faa.gz
* annotations: GCF_000146045.2_R64_genomic.gff.gz

```
mkdir -p reference
baseurl="https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/146/045/GCF_000146045.2_R64/"
wget -P reference ${baseurl}/GCF_000146045.2_R64_genomic.fna.gz
wget -P reference ${baseurl}/GCF_000146045.2_R64_protein.faa.gz
wget -P reference ${baseurl}/GCF_000146045.2_R64_genomic.gff.gz
```

These files will be used at later stages.

*[[back-to-top](#top)]*  

## Analysis & Results

The workflow is detailed in the next sections and commands are added at each step, considering that the user is working in a writable project folder, has sufficient rights to create folders and save files, and has installed the necessary programs (not detailed here). For a number of resources, **conda** install was done and should be reproducible on the user computer provided _[miniconda](https://docs.conda.io/en/latest/miniconda.html)_ has been installed and configured correctly. 

We provide a conda config file **[yeast_asm_environment.yml](https://github.com/splaisan/analyses/blob/main/uploads/conda_envs/yeast_asm_environment.yml)** which should allow you to reproduce the environment used in this report. Since this env has been built sequentially, it is possible that some packages refuse to install, in which case you can create a single env for refractory tools.

*[[back-to-top](#top)]*  

### Raw Data

The [SRR18210286](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR18210286) reads used in this tutorial was obtained from the SRA project 
[PRJNA792930](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA792930).

![](https://github.com/splaisan/analyses/blob/main/pictures/SRR18210286_data.png?raw=true)

--

The SRA data was downloaded and converted to Fastq using the **[NCBI SRA tools](https://github.com/ncbi/sra-tools)** (version 2.8.0).

```
# sra_tools installed with conda
mkdir -p sra rawreads
sraid=SRR18210286
thr=8
prefetch -O sra ${sraid}

# convert to fastq with sra-tools version 2.x
fastq-dump -O rawreads -origfmt -I --split-files --gzip ${sraid}

# NOTE with the more recent 3.0 version of the tools
#      fasterq-dump replaced fastq-dump and is much faster indeed
fasterq-dump -e ${thr} -O rawreads -S sra/${sraid}/${sraid}.sra && \
  bgzip -@ ${thr} rawreads/${sraid}.fastq

# resulting in a file: rawreads/SRR18210286.fastq.gz
```

*[[back-to-top](#top)]*  

### Filtering reads for a 100x genome coverage depth

A subset of 100x coverage was extracted from the big raw reads file (380x coverage) with _[filterlong](https://github.com/rrwick/Filtlong)_ (version 0.2.1) in order to have sufficient (yet reasonable) data for assembly. During filtering, shorter than 10kb reads were excluded and only the 95% best average quality reads were retained.

```
# installed with conda
# >10kb
# 100x depth for S288c (12Mb)
# remove worse 5% by quality

mkdir -p reads

filtlong \
  --min_length 10000 \
  --target_bases 1200000000 \
  --keep_percent 95 \
  rawreads/SRR18210286.fastq.gz | \
  bgzip -c > reads/SRR18210286_HiFi_gt10k_100x.fq.gz

# filterlong analyzed 227,298 reads (4,583,595,361 bp) in the input file and kept 50'892 reads (1,200,003,122 bp)
```

*[[back-to-top](#top)]* 

### QC of the resulting reads 

The reads were analyzed using _[FastQC](https://github.com/s-andrews/FastQC)_ (version 0.11.9)

```
mkdir -p reads/fastqc_results
fastqc -o reads/fastqc_results reads/SRR18210286_HiFi_gt10k_100x.fq.gz
```

![](https://github.com/splaisan/analyses/blob/main/pictures/SRR18210286_fastqc.png?raw=true)

The size distribution of the reads shows a N50 / N90 of 23582 bp / 19106 bp, corresponding to a very good quality HiFi library.

*[[back-to-top](#top)]*  

### De Novo assembly of the reads using Flye

The filtered HiFi read subsets were assembled using **Flye** (version 2.9.1-b1780), resulting in a multifasta files containing contigs for the host genome and for potential extra-chromosomal plasmids.

**The initial step is using the longest 40x reads for contig assembly and all reads are then used for later processes.**

```
# Flye installed using conda
mkdir -p 100x_Flye_assembly

reads="reads/SRR18210286_HiFi_gt10k_100x.fq.gz"
thr=24

flye --pacbio-hifi \
  ${reads} \
  --out-dir 100x_Flye_assembly \
  --genome-size 12m \
  --threads ${thr} \
  --asm-coverage 40
```

Flye reported the following metrics:

* Total length:   12881856
* Fragments:      60
* Fragments N50:  724534
* Largest frg:    1472942
* Scaffolds:      0
* Mean coverage:  90

The Flye assembly produced several important files among which:

* a summary of the assembly: assembly_info.txt (reproduced next)
* the assembly in Fasta format: assembly.fasta
* an assembly graph: assembly_graph.gfa

*only contigs larger than 100kb are listed here*

| seq_name   | length  | cov. | circ. | repeat | mult. | alt_group | graph_path                               |
|------------|---------|------|-------|--------|-------|-----------|------------------------------------------|
| contig_30  | 1472942 | 96   | N     | N      | 1     | *         | *,30,*                                   |
| contig_33  | 1060609 | 98   | N     | N      | 1     | *         | *,33,*                                   |
| contig_100 | 902343  | 97   | N     | N      | 1     | *         | *,100,*                                  |
| contig_11  | 866978  | 99   | N     | N      | 1     | *         | *,11                                     |
| contig_99  | 834891  | 99   | N     | N      | 1     | *         | *,-6,99,*                                |
| contig_105 | 780267  | 97   | N     | N      | 1     | *         | *,105,*                                  |
| contig_7   | 724534  | 95   | N     | N      | 1     | *         | *,-63,7                                  |
| contig_103 | 675125  | 100  | N     | N      | 1     | *         | *,103,*                                  |
| contig_106 | 624754  | 96   | N     | N      | 1     | *         | 106,*                                    |
| contig_98  | 590312  | 97   | N     | N      | 1     | *         | *,98,*                                   |
| contig_102 | 564595  | 96   | N     | N      | 1     | *         | 102,*                                    |
| contig_2   | 509594  | 93   | N     | N      | 1     | *         | 2,6,*                                    |
| contig_91  | 477797  | 96   | N     | N      | 1     | *         | *,91,-20,-101,-20,-101,-20,-101,-20,-101 |
| contig_42  | 432189  | 98   | N     | N      | 1     | *         | *,42,*                                   |
| contig_104 | 369953  | 95   | N     | N      | 1     | *         | *,-63,104                                |
| contig_8   | 287696  | 97   | N     | N      | 1     | *         | *,8,*                                    |
| contig_72  | 199833  | 87   | N     | N      | 1     | *         | 72,*                                     |
| contig_23  | 133434  | 106  | N     | N      | 1     | *         | *,23                                     |
| contig_69  | 108934  | 33   | N     | N      | 1     | *         | *,67,69                                  |
| contig_68  | 108928  | 28   | N     | N      | 1     | *         | *,67,68                                  |

The Flye assembly graphs can be converted to a plot with _Bandage_ (version 0.8.1) which illustrate the linear or circular character of the different contigs and their relationships.

```
# bandage installed with conda
gfa="100x_Flye_assembly/assembly_graph.gfa"

Bandage image \
  ${gfa} \
  100x_Flye_assembly/s288c_bandage_plot.png \
  --names \
  --depth \
  --lengths \
  --fontsize 6 \
  --edgelen 50 \
  --toutline 2 \
  --minnodlen 50 \
  --colour blastsolid
```

![](https://github.com/splaisan/analyses/blob/main/pictures/s288c_bandage_plot.png?raw=true)

*[[back-to-top](#top)]*  

### QC of the assembly and comparison to s288c

**Quast analysis of the assembly**

_Quast_ []() (version 5.2.0) was used to evaluate the assembly and compare it to the reference genome

```
# quast installed with conda
mkdir -p assembly_QC

gunzip -c reference/Saccharomyces_cerevisiae.R64-1-1.dna.toplevel.fa.gz > assembly_QC/s288c.fa
gunzip -c reference/Saccharomyces_cerevisiae.R64-1-1.107.gff3.gz > assembly_QC/s288c.gff
cp 100x_Flye_assembly/assembly.fasta assembly_QC/Flye_denovo_100x.fa

cd assembly_QC
thr=8

quast -o quast_out \
  -r s288c.fa \
  -g s288c.gff \
  -t ${thr} \
  --min-identity=85 \
  -l "s288c,Flye_denovo_100x" \
  s288c.fa \
  Flye_denovo_100x.fa

cd ../
```

![](https://github.com/splaisan/analyses/blob/main/pictures/s288c_quast_QC.png?raw=true)

*[[back-to-top](#top)]*  

**pairwise alignment of the de-novo and reference genomes**

Both genomes were aligned using _Mummer4_ (version 4.0.0rc1) and a bi-plot produced from the results.

```
# mummer4 installed with conda
# we used here a custom script mummer_biplot.sh that can be found on our wiki:
# https://github.com/Nucleomics-VIB/ngs-tools/blob/master/mummer_biplot.sh

mummer_biplot.sh \
  -o assembly_QC/denovo_vs_s288c \
  -c 100 -I 98 -L 100 -f png -T 8 \
  -x assembly_QC/s288c.fa \
  -y 100x_Flye_assembly/assembly.fasta && \
  mv assembly_vs_s288c_mummer3-log_1664891829.txt assembly_QC/denovo_vs_s288c/
```

![](https://github.com/splaisan/analyses/blob/main/pictures/s288c_mummer_biplot.png?raw=true)

The two assemblies appears as a nice diagonal, suggesting a nice sequence homology and content.

*[[back-to-top](#top)]*  

**BUSCO analysis of the assembly**

Although classically used for the QC of eukaryote assemblies, _BUSCO_ (version 5.3.2) can also be applied to prokaryote data.

```
# BUSCO is installed from a docker image
# from https://busco.ezlab.org/busco_userguide.html#manage-run-parameters-in-config-files

mkdir -p assembly_QC/busco_out
thr=8

sudo docker run -u $(id -u) -v $(pwd):/host_mount -w /host_mount ezlabgva/busco:v5.3.2_cv1 busco \
  --augustus \
  --augustus_species saccharomyces_cerevisiae_S288C \
  --mode genome \
  --lineage_dataset saccharomycetes_odb10 \
  -o assembly_QC/Flye_busco_out \
  -i 100x_Flye_assembly/assembly.fasta \
  -c ${thr}

# also run on ref genome
sudo docker run -u $(id -u) -v $(pwd):/host_mount -w /host_mount ezlabgva/busco:v5.3.2_cv1 busco \
  --augustus \
  --augustus_species saccharomyces_cerevisiae_S288C \
  --mode genome \
  --lineage_dataset saccharomycetes_odb10 \
  -o assembly_QC/ref_busco_out \
  -i assembly_QC/s288c.fa \
  -c ${thr}

# copy for multi-plot
mkdir -p assembly_QC/busco_plot

cp Flye_busco_out/short_summary.specific.saccharomycetes_odb10.Flye_busco_out.txt \ 
  busco_plot/short_summary.specific.saccharomycetes_odb10.Flye_denovo.txt

cp ref_busco_out/short_summary.specific.saccharomycetes_odb10.ref_busco_out.txt \ 
  busco_plot/short_summary.specific.saccharomycetes_odb10.s288c.txt

# plot
sudo docker run -u $(id -u) -v $PWD:/busco_wd ezlabgva/busco:v5.3.2_cv1 /usr/local/bin/generate_plot.py -wd assembly_QC/busco_plot
```

**BUSCO results for the Flye assembly genome**

```
--------------------------------------------------
|Results from dataset saccharomycetes_odb10       |
--------------------------------------------------
|C:99.4%[S:93.4%,D:6.0%],F:0.0%,M:0.6%,n:2137     |
|2125   Complete BUSCOs (C)                       |
|1996   Complete and single-copy BUSCOs (S)       |
|129    Complete and duplicated BUSCOs (D)        |
|0      Fragmented BUSCOs (F)                     |
|12     Missing BUSCOs (M)                        |
|2137   Total BUSCO groups searched               |
--------------------------------------------------
```

**BUSCO results for the s288c reference genome**

```
--------------------------------------------------
|Results from dataset saccharomycetes_odb10       |
--------------------------------------------------
|C:99.5%[S:97.3%,D:2.2%],F:0.0%,M:0.5%,n:2137     |
|2126   Complete BUSCOs (C)                       |
|2080   Complete and single-copy BUSCOs (S)       |
|46     Complete and duplicated BUSCOs (D)        |
|0      Fragmented BUSCOs (F)                     |
|11     Missing BUSCOs (M)                        |
|2137   Total BUSCO groups searched               |
--------------------------------------------------

```

![](https://github.com/splaisan/analyses/blob/main/pictures/s288c_busco_figure.png?raw=true)

*[[back-to-top](#top)]*  

### Assembly polishing with Pilon

The contigs obtained with Flye were further polished *using the complete merged HiFi data* and the **Pilon** tool (version 1.24) [Walker et al, 2014](https://doi.org/10.1371/journal.pone.0112963). 

Note: Although Flye already performs polishing, this extra step introduced a few sequence edits and was performed to comply with state of the art workflows and take advantage from the full sequencing data.

\footnotesize

```
# pilon installed with conda 
# as well as bwa 0.7.17-r1188, sambamba 0.8.2, and samtools 1.15
# install samtools with 'conda install -c conda-forge -c bioconda samtools' to get the right openssl installed

base=$PWD
smpl=SRR18210286
thr=8
thr2=4

outfolder=100x_Flye_assembly_pilon
mkdir -p ${outfolder} && cd ${outfolder}

cp ../100x_Flye_assembly/assembly.fasta flye-asm_${smpl}.fa

bwa index -p flye-asm_${smpl} flye-asm_${smpl}.fa
bwa mem -t ${thr} flye-asm_${smpl} ../reads/SRR18210286_HiFi_gt10k_100x.fq.gz \
  | samtools sort -@ ${thr2} -O bam -o align_flye.asm.${smpl}.bam && \
  samtools index -@ ${thr2} align_flye.asm.${smpl}.bam

# mark duplicates
sambamba markdup -t ${thr} align_flye.asm.${smpl}.bam align_flye.asm.${smpl}_markdup.bam

# filter high quality mappings for correction
samtools view -@ ${thr2} -b -q 30 align_flye.asm.${smpl}_markdup.bam > align_filter.bam && \
  samtools index -@ ${thr2} align_filter.bam

java -Xmx20G -jar $CONDA_PREFIX/share/pilon-1.24-0/pilon.jar \
  --genome flye-asm_${smpl}.fa \
  --frags align_filter.bam \
  --fix snps,indels \
  --output flye-polished_${smpl} \
  --vcf

cd ${base}
```

*[[back-to-top](#top)]* 

### Assembly reference scaffolding using ragtag

Since denovo assembly contigs bear arbitrary names and often correspond to chromosome fragments (arms), it was decided to scaffold the Flye assemblies using the public *Saccharomyces_cerevisiae.R64-1-1* reference as guide and the **ragtag** tool (version 2.1.0) [Alonge et al, 2021](https://doi.org/10.1101/2021.11.18.469135).

The obtained scaffolded assemblies bear the official chromosome names where scaffolding succeeded and retain the Flye contig names for non-scaffolded contigs.

```
# ragtag installed with conda 
base=$PWD
smpl=SRR18210286

thr=8
# since busco seem to take two threads per sample
thr2=4

######################
# RagTag scaffolding
######################

outfolder=100x_Flye_assembly_ragtag
mkdir -p ${outfolder} && cd ${outfolder}

cp ../100x_Flye_assembly_pilon/flye-polished_${smpl}.fasta flye-polished_${smpl}.fa

asm=flye-polished_${smpl}.fa
reads=../reads/SRR18210286_HiFi_gt10k_100x.fq.gz
ref=../reference/Sc.R64-1-1.fa
minimappath=$(which minimap2)

# correct
echo "# run ragtag correction for ${smpl}"

ragtag.py correct \
  ${ref} \
  ${asm} \
  -t ${thr} \
  --aligner ${minimappath} \
  --inter \
  -R ${reads} \
  -T corr \
  -w \
  -u \
  -o ragtag_${smpl}

# scaffold
echo "# run ragtag scaffolding for ${smpl}"

ragtag.py scaffold \
  ${ref} \
  ragtag_${smpl}/ragtag.correct.fasta \
  -t ${thr} \
  --aligner ${minimappath} \
  -w \
  -u \
  -o ragtag_${smpl}

# copy final results back
cp ragtag_${smpl}/ragtag.scaffold.fasta ragtag_scaffolds_${smpl}.fa

# rename and replace long fasta headers in ragtag scaffold output
sed -i 's/contig_\(.*\)_pilon_\(.*_.*\)_+/\1_\2/g' ragtag_scaffolds_${smpl}.fa
sed -i 's/_RagTag//g' ragtag_scaffolds_${smpl}.fa
sed -i 's/>contig_/>/g' ragtag_scaffolds_${smpl}.fa
```

*[[back-to-top](#top)]*  

### Compare the corrected and scaffolded assembly to the reference

The resulting 'final assembly' is compared to the reference as done with the primary assembly to detect any introduced biases (eg translocations and large misassemblies)

```
# mummer4, quast, installed with conda
# busco run from docker image
# mummer_biplot.sh from our git: https://github.com/Nucleomics-VIB/ngs-tools/blob/master/mummer_biplot.sh

## run in the ragtag outfolder

smpl=SRR18210286

thr=8
# since busco seem to take two threads per sample
thr2=4

#################
# mummer biplot
#################

conda deactivate
conda activate mummer4

echo "# create assembly biplot for ${smpl}"

mummer_biplot.sh \
  -x ${ref} \
  -y ragtag_scaffolds_${smpl}.fa \
  -o ragtag_scaffolds_${smpl}-vs-R64 \
  -t nucmer \
  -T ${thr} \
  -f png && mv *_mummer3-log_* ragtag_scaffolds_${smpl}-vs-R64/

conda deactivate

#########
# QUAST
#########

conda activate quast

ref=../reference/Sc.R64-1-1.fa
gff3=../reference/Sc.R64-1-1.107.gff3

quast -o quast_${smpl} \
  -r ${ref} \
  -g ${gff3} \
  -t ${thr} \
  --min-identity=85 \
  -l "s288c, Flye-primary, Flye-final" \
  ${ref} \
  ../100x_Flye_assembly/assembly.fasta \
  ragtag_scaffolds_${smpl}.fa

conda deactivate

#########
# BUSCO
#########

# from https://busco.ezlab.org/busco_userguide.html#manage-run-parameters-in-config-files
mkdir -p ../BUSCO_summaries_ragtag
mkdir -p busco_${smpl} && cd busco_${smpl}
cp ../ragtag_scaffolds_${smpl}.fa ragtag_asm.fna

sudo docker run -u $(id -u) -v $(pwd):/host_mount -w /host_mount ezlabgva/busco:v5.3.2_cv1 busco \
  --augustus \
  --augustus_species saccharomyces_cerevisiae_S288C \
  --mode genome \
  -o busco_out \
  -i ragtag_asm.fna \
  -c ${thr2}

# copy for multi-plot
cp busco_out/short_summary.specific.saccharomycetes_odb10.busco_out.txt \
  ../../BUSCO_summaries_ragtag/short_summary.specific.saccharomycetes_odb10.${smpl}.txt

cd ${base}

exit 0
```

**pairwise alignment of the final assembly with the reference**

![](https://github.com/splaisan/analyses/blob/main/pictures/s288c_final-asm_mummer_biplot.png?raw=true)

**Quast results for the primary and final assembly compared to the reference**

![](https://github.com/splaisan/analyses/blob/main/pictures/s288c_final-asm_quast.png?raw=true)


*[[back-to-top](#top)]*  

### Add gene annotations to the final assembly using Prokka

The final (rotated) assembly file was annotated using _Prokka_ (version 1.13) to locate bacterial genes and other genomic entities. Results are reported in multiple formats including *genbank*, a format suitable for visualization in various molecular biology programs (eg CLC workbench) or for submission to repositories after editing the contig names to more suitable strings.

**Note:** We renamed 'contig_1' in the final assembly to something more explicit before running Prokka to produced a perfect dataset for submission to NCBI

```
# installed in a separate env to provide the blastp version required for prokka
# with 'conda install -c conda-forge -c bioconda -c defaults prokka'

# rename contig_1 to a better label
cat 100x_final_assembly/Flye_denovo_100x.fasta \
  | sed 's/contig_1/Escherichia_coli K12 denovo assembled with Flye from PRJNA603343/' \
  > 100x_final_assembly/Flye_denovo_100x_renamed.fasta

asm="100x_final_assembly/Flye_denovo_100x_renamed.fasta"
thr=24

# extract asm name
pfx=$(basename ${asm})
pfx=${pfx%_100x.fasta}

prokka \
  --cpus ${thr} \
  --force \
  --outdir 100x_final_assembly \
  --kingdom "Bacteria" \
  --genus "Escherichia" \
  --species "coli" \
  --strain "K12" \
  --gram "-" \
  --prefix ${pfx}_annotated \
  --rfam \
  --usegenus \
  ${asm}
```

Annotation results were as follows:

```
organism: Escherichia coli K12 
contigs: 1
bases: 4642499
CDS: 4307
misc_RNA: 279
rRNA: 22
repeat_region: 2
tRNA: 88
tmRNA: 1
```

**Prokka output Files** (from the [*Prokka documentation page*](https://github.com/tseemann/prokka))

```
-   .gff This is the master annotation in GFF3 format, containing both sequences and annotations. It can be viewed directly in Artemis or IGV.
-   .gbk This is a standard Genbank file derived from the master .gff. If the input to prokka was a multi-FASTA, then this will be a multi-Genbank, with one record for each sequence.
-   .fna Nucleotide FASTA file of the input contig sequences.
-   .faa Protein FASTA file of the translated CDS sequences.
-   .ffn Nucleotide FASTA file of all the prediction transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA)
-   .sqn An ASN1 format "Sequin" file for submission to Genbank. It needs to be edited to set the correct taxonomy, authors, related publication etc.
-   .fsa Nucleotide FASTA file of the input contig sequences, used by "tbl2asn" to create the .sqn file. It is mostly the same as the .fna file, but with extra Sequin tags in the sequence description lines.
-   .tbl Feature Table file, used by "tbl2asn" to create the .sqn file.
-   .err Unacceptable annotations - the NCBI discrepancy report.
-   .log Contains all the output that Prokka produced during its run. This is a record of what settings you used, even if the --quiet option was enabled.
-   .txt Statistics relating to the annotated features found.
-   .tsv Tab-separated file of all features: locus_tag,ftype,len_bp,gene,EC_number,COG,product
```

**Note:** The review of the produced genbank file confirms that **circlator** did the correct job of rotating **dnaA** in pole-position.

```
LOCUS       Escherichia_coli     4642499 bp    DNA     linear   BCT 29-SEP-2022
DEFINITION  Escherichia coli strain K12.
ACCESSION   
VERSION
KEYWORDS    .
SOURCE      Escherichia coli
  ORGANISM  Escherichia coli
            Bacteria; Proteobacteria; gamma subdivision; Enterobacteriaceae;
            Escherichia.
COMMENT     Annotated using prokka 1.14.6 from
            https://github.com/tseemann/prokka.
FEATURES             Location/Qualifiers
     source          1..4642499
                     /organism="Escherichia coli"
                     /mol_type="genomic DNA"
                     /strain="K12"
                     /db_xref="taxon:562"
     CDS             70..1404
                     /gene="dnaA"
                     /locus_tag="NNGGOCAE_00001"
                     /inference="ab initio prediction:Prodigal:002006"
                     /inference="similar to AA sequence:RefSeq:PD03831"
                     /codon_start=1
                     /transl_table=11
                     /product="chromosomal replication initiator protein DnaA;
                     DNA-binding transcriptional dual regulator"
                     /translation="MWIRPLQAELSDNTLALYAPNRFVLDWVRDKYLNNINGLLTSFC
                     GADAPQLRFEVGTKPVTQTPQAAVTSNVAAPAQVAQTQPQRAAPSTRSGWDNVPAPAE
                     PTYRSNVNVKHTFDNFVEGKSNQLARAAARQVADNPGGAYNPLFLYGGTGLGKTHLLH
                     AVGNGIMARKPNAKVVYMHSERFVQDMVKALQNNAIEEFKRYYRSVDALLIDDIQFFA
                     NKERSQEEFFHTFNALLEGNQQIILTSDRYPKEINGVEDRLKSRFGWGLTVAIEPPEL
                     ETRVAILMKKADENDIRLPGEVAFFIAKRLRSNVRELEGALNRVIANANFTGRAITID
                     FVREALRDLLALQEKLVTIDNIQKTVAEYYKIKVADLLSKRRSRSVARPRQMAMALAK
                     ELTNHSLPEIGDAFGGRDHTTVLHACRKIEQLREESHDIKEDFSNLIRTLSS"
```

*[[back-to-top](#top)]*  

## Conclusion

This concludes this overview of denovo assembly steps of a bacterial genome.

This workflow can be easily adapted to support multiple samples as obtained from a typical Sequel-IIE run, which, if successful, can accommodate 12-20 barcoded genomes.

*[[back-to-top](#top)]*  
