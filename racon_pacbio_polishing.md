## This page illustrate the process of polishing long reads with themselves and racon

_created: 2020-06-29_

This is a very lengthy and resource remanding process, do not try it at once with all threads unless you have huge amounts or RAM (see plot)
Also, split your reads in bins of few 1000's or risk to fill the RAM and crash.

Reference: **[link to the *racon* support page describing the commands](https://github.com/isovic/racon/issues/39)**

## Aim

Obtain higher quality reads from an in-silico selected subset of PacBio RSII sequencing data corresponding to all reads aligning to the public reference chloroplast of a plant species. This data was quite old and the base-call quality at the time quite low, leading to de-novo assembly of the organelle with many errors. We polished the reads here in order to trey obtain a better assembly from the data and have less post-assembly polishing to apply.

As seen by the runtime of the racon read polishing, this is not an efficient approach but it can be useful in other specific situations and is shared here. 

## Method

*[[back-to-top](#top)]* 

### Monitoring resources

After a number of test runs, we choose to split the data in bins of 1000 reads (4000 fastq lines) in order to maximize the usage of the RAM and limit the size of the mapping output.

REM: We output here overlaps in SAM format although it will also likely work with the default PAF format (smaller in footprint)

The plot below shows the usage of CPU and RAM across the full process of the first read bin. The *minimap2* step takes place between time 0 and ~1000, followed by the racon command.

The resulting output files are 24GB for the *overlap.sam* data and a few MB for the polished fastA file.

![monitoring](https://raw.githubusercontent.com/splaisan/analyses/master/pictures/racon_monitoring_plot.png)

### Commands

*[[back-to-top](#top)]* 

We start by splitting a relatively large fastQ file (gzipped to 390Mb, ca 39000 reads) into bins of 1000 reads (4000 lines)

```
input=pacbio_reads.fq.gz
binsize=4000
mkdir -p readbins/
zcat -f ${input} | split -a 2 --additional-suffix ".fq" -d -l ${binsize} - readbins/reads_
```

The next command (*minimap2*) takes the first subset of reads (1000) and aligns them against the full read dataset to find overlaps. It will eventually be applied to each subset one after the other using a loop. We set the number of threads to a reasonable value here and you should find the optimal value for your own system. In our case, 40 threads use 50GB RAM for such small read subset but this is relative to the full dataset as well.

```
thr=40
subset=reads_00.fq
fq=readbins/${subset}

minimap2 \
  -t ${thr} \
  -ax ava-pb \
  --dual=yes \
  ${fq} \
  ${input} \
  > overlaps.sam
```

The second command (*racon*) takes the full `$input` readset, `overlaps.sam` and the read `${subset}` to produce a polished version of the latter `${subset%fq}.fa`.

```
thr=40
subset=reads_00.fq
fq=readbins/${subset}
output=${subset%fq}.fa
mkdir -p polished

racon -t ${thr} \
  -f \
  ${input} \
  overlaps.sam \
  ${fq} \
  > polished/${output}
```

During the run a number of messages are displayed, informing the user about possible chimeric reads or other important notices.
This single job can be repeated for all other bins and let to run for quite some time to complete (>24h in this case, and for an input read file of only 39000 selected reads)

## Results

*[[back-to-top](#top)]* 

### Evaluation of the polishing in IGV

The raw reads or polished version thereof were aligned to the reference genome (canu assembly polished with PE-reads) and visualized in IGV. The raw reads present many more typical long-read indels than after racon polishing as seen below.

![igv](https://raw.githubusercontent.com/splaisan/analyses/master/pictures/IGV_racon_polishing.png)

The clear improvement in base-call quality makes polished reads more likely to correctly call short variants incl InDels and SNVs (not done here)

### De Novo assembly using polished reads

As a comparison, the original reads (fastQ) OR polished reads (fastA) were used to perform de novo assembly using canu (standard arguments) and the resulting chloroplast assembly imported in IGV as a novel reference genome to visualize read alignments as above.

The first `~20k` polished reads (N50~11kb) were used for the assembly, corresponding to `~1000x` coverage depth for a chloroplast of 160kb.

#### Raw PacBio RSII read assembly

The obtained assembly includes a circular contig **tig00000001** corresponding to the chloroplast and with likely duplicated ends. The smaller contigs are mitochondrial fragments assembled from reads wrongly aligned to the chloroplast public genome during read selection.

```
>tig00000001 len=175372 reads=377 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes
>tig00000002 len=12587 reads=12 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no
>tig00000003 len=10790 reads=9 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no
>tig00000005 len=4669 reads=3 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no
>tig00000008 len=12956 reads=10 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no
```

The obtained raw-read assembly contigs align to the public reference (x-axis)

![mummer_canu_raw](https://raw.githubusercontent.com/splaisan/analyses/master/pictures/mummer_canu_raw.png)

#### Racon-polished PacBio RSII read assembly

The obtained assembly includes a larger contig **tig00000001** which displays a length close to expectation but lacks circular evidence. 

```
>tig00000001 len=153199 reads=362 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no
>tig00000005 len=23976 reads=5 class=contig suggestRepeat=no suggestBubble=yes suggestCircular=no
>tig00000008 len=10330 reads=5 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no
```

This lack of completeness is likely due to excess correction during the assembly process. We tried assembling the polished reads as if they were HiFi reads (canu-Hifi pipeline) but this was not a success with no large contig found)

The obtained racon-polished read assembly contigs align to the public reference (x-axis)

![mummer_canu_polished](https://raw.githubusercontent.com/splaisan/analyses/master/pictures/mummer_canu_polished.png)

A pairwise mummer comparison highlights the correspondence between contigs in both assemblies (x-axis for the *raw-assembly*, y-axis for the *polished assembly*).

![mummer_canu_pairwise](https://raw.githubusercontent.com/splaisan/analyses/master/pictures/mummer_canu_pairwise.png)

**REM:** The assemblies show inversion patterns when compared to the public reference. This is in part due to the presence of a long repeat region in the chloroplast combined with the relative excess of read data used in this experiment, leading to canu misassembly points a the border of the long repeat region.

## Appendix

### Full script for racon polishing

*[[back-to-top](#top)]* 

The code below was applied to the full data and is using _88 threads_ for 16 bins of 2500 reads each and up to _~100-200GB_ RAM at peak. Each bin took about _4:30h_ to polish using these settings.

```
#!/bin/bash

input=pacbio_reads.fq.gz
thr=88

# 4 lines per fastq record! 2500 eads=10000 lines
binsize=10000

echo "# creating read subsets"
mkdir -p readbins/
rm readbins/*
zcat -f ${input} | split -a 2 --additional-suffix ".fq" -d -l ${binsize} - readbins/reads_

mkdir -p polished
rm polished/*

start=$(date +%s)

# loop through bins and polish
for fq in readbins/reads_*; do

loopstart=$(date +%s)

bin=${fq#readbins/reads_}
bin=${bin%.fq}

echo "# finding overlaps in bin: ${bin}"
cmd="minimap2 \
  -t ${thr} \
  -ax ava-pb \
  --dual=yes \
  ${fq} \
  ${input} \
  > overlaps.sam"

echo "# ${cmd}"
eval ${cmd}

echo "# polishing bin: ${bin}"
cmd="racon -t ${thr} \
  -f \
  ${input} \
  overlaps.sam \
  ${fq} \
  > polished/$(basename ${input%.fq.gz}_${bin}.fa) \
&& rm overlaps.sam"

echo "# ${cmd}"
eval ${cmd}

loopend=$(date +%s)
loopdur=$(echo "${loopend}-${loopstart}" | bc)
echo "# done processing bin: ${bin} in $(date -d@${loopdur} -u +%H:%M:%S)"

done 

# merge all polished files into one
cat polished/*.fa >> $(basename ${input%.fq.gz}.fa)

end=$(date +%s)
dur=$(echo "${end}-${start}" | bc)
echo "Done in $(date -d@${dur} -u +%H:%M:%S)"

```

### example output from bin 00

```
# finding overlaps in bin: 00
# minimap2   -t 88   -ax ava-pb   --dual=yes   readbins/reads_00.fq   pacbio_reads.fq.gz   > overlaps.sam
[M::mm_idx_gen::1.279*1.00] collected minimizers
[M::mm_idx_gen::1.822*2.29] sorted minimizers
[M::main::1.823*2.29] loaded/built the index for 2500 target sequence(s)
[M::mm_mapopt_update::1.935*2.22] mid_occ = 97
[M::mm_idx_stat] kmer size: 19; skip: 5; is_hpc: 1; #seq: 2500
[M::mm_idx_stat::1.982*2.19] distinct minimizers: 4478859 (84.86% are singletons); average occurrences: 1.614; average spacing: 4.365; total length: 31558326
[M::worker_pipeline::2653.703*45.32] mapped 39101 sequences
[M::main] Version: 2.17-r974-dirty
[M::main] CMD: minimap2 -t 88 -ax ava-pb --dual=yes readbins/reads_00.fq pacbio_reads.fq.gz
[M::main] Real time: 2653.840 sec; CPU: 120278.420 sec; Peak RSS: 159.276 GB
# polishing bin: 00
# racon -t 88   -f   pacbio_reads.fq.gz   overlaps.sam   readbins/reads_00.fq   > polished/pacbio_reads_00.fa && rm overlaps.sam
[racon::Polisher::initialize] loaded target sequences 0.226463 s
[racon::Polisher::initialize] loaded sequences 7.315118 s
[racon::Polisher::initialize] loaded overlaps 415.957050 s
[racon::Polisher::initialize] aligning overlaps [====================] 166.113732 s
[racon::Polisher::initialize] transformed data into windows 144.847023 s
[racon::Window::generate_consensus] warning: contig 1817 might be chimeric in window 16!
[racon::Polisher::polish] generating consensus [====================] 12710.149773 s
[racon::Polisher::] total = 13446.701390 s
# done processing bin: 00 in 04:28:28
```
<hr>

**Please let me know if you find typos or inconsistencies and of course suggest additional tracks using the Issue tracker above**

*&copy;Stephane Plaisance, VIB-Nucleomics Core*