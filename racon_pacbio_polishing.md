## This page illustrate the process of polishing long reads with themselves and racon

_created: 2020-06-29_

This is a very lengthy and resource remanding process, do not try it at once with all threads unless you have huge amounts or RAM (see plot)
Also, split your reads in bins of few 1000's or risk to fill the RAM and crash.

Reference: **[link to the *racon* support page describing the commands](https://github.com/isovic/racon/issues/39)**

## Aim

Obtain higher quality reads from a subset of RSI sequencing data corresponding to all reads aligning to the chloroplast of a plant species. This data was quite old and the base-call quality at the time quite low, leading to de-novo assembly of the organelle with many errors. We polished the reads here in order to trey obtain a better assembly from the data and have less post-assembly polishing to apply.

As seen by the runtime of the racon read polishing, this is not an efficient approach but it can be useful in other specific situations and is shared here. 

## Method

### Monitoring resources

After a number of test runs, we choose to split the data in bins of 1000 reads (4000 fastq lines) in order to maximize the usage of the RAM and limit the size of the mapping output.

REM: We output here overlaps in SAM format although it will also likely work with the default PAF format (smaller in footprint)

The plot below shows the usage of CPU and RAM across the full process of the first read bin. The *minimap2* step takes place between time 0 and ~1000, followed by the racon command.

The resulting output files are 24GB for the *overlap.sam* data and a few MB for the polished fastA file.

![monitoring](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/racon_monitoring_plot.png)

### Commands

We start by splitting a relatively large fastQ file (ca 39000 reads) into bins of 1000 reads (4000 lines)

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

The second command (*racon*) takes the full readset (*$input*), the overlaps (*overlaps.sam*) and the read subset (*${subset}*) to produce a polished version of the latter (${subset%fq}.fa).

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
This single job can be repeated for all other bins and let to run for quite some time to complete (>24h in my case, and for an input read file of only 39000 selected reads)

## Final full script 

The code below was applied to the full data and is using 88 threads for bins of 2500 reads and up to 200GB RAM at peak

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