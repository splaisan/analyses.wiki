ChopChop was initially published in **[2014](https://academic.oup.com/nar/article/42/W1/W401/2437392)** and the current version 3 was published in **[2019](https://academic.oup.com/nar/article/47/W1/W171/5491735)**

The command-line version can be found on **[bitbucket](https://bitbucket.org/valenlab/chopchop/src/master/)**

**[ChopChop V3](http://doi.org/10.1093/nar/gkz365)** can be used [online](https://chopchop.cbu.uib.no/) for standard genomes but when yours is absent, confidential, or just *too exotic*, you are left with no other solution than creating your own **ChopChop** reference data using a **[local ChopChop installation](https://bitbucket.org/valenlab/chopchop/src/master/)**.

The protocol below was used to add four reporter genes (ORF's) to the **human hg38 assembly** with as aim to predict scRNA guides and order them from **[IDT](https://eu.idtdna.com/site/order/designtool/index/CRISPR_CUSTOM)**.

The ORF's were extracted from _[addgene vectors](https://www.addgene.org/collections/)_ and retroviruses and the remaining of the sequences present in these constructs was purposely ignored so that we design universal guides applicable to any transgene product using one or more of these reporters.

You can adapt easily the following code to replace the reporters by your own.

## Install ChopChop dependencies

ChopChop requires specific python libraries that may be different from those present on your machine. The best is to install ChopChop from source and create a specific conda environment to run it where you can add all dependencies.

The commands below were successful on my machine

```
conda create -n chopchop python=2.7
conda activate chopchop
conda install -c bioconda pandas
conda install -c bioconda argparse
conda install -c conda-forge biopython
conda install -c conda-forge keras
conda install -c conda-forge np_utils
conda install -c anaconda scikit-learn==0.18.1
conda install -c anaconda mysql-python
```

Note: pickle is now part of the base python.

_After that I could use chopchop using the DOENCH_2016 scoring method_

## Get the hg38 gene_table from the table browser

The Table format for the hg38 assembly is obtained from the _**[UCSC table browser](https://genome.ucsc.edu/cgi-bin/hgTables?hgsid=1102027271_LF2Qsr9a4pcUapIe9fVKlTX2nQdZ&clade=mammal&org=Human&db=hg38&hgta_group=genes&hgta_track=refSeqComposite&hgta_table=0&hgta_regionType=range&position=chrX%3A15%2C560%2C138-15%2C602%2C945&hgta_outputType=bed&hgta_outFileName=)**_ by selecting:

<img src="https://raw.githubusercontent.com/splaisan/analyses/master/pictures/ucsc_tables.png?raw=true" alt="UCSC" style="width: 600px;"/>

* mammal / human / hg38
* genes & gene predictions NCBI Refseq
* save to a local file as BED browser extensible format
* rename the file **hg38.gene_table**

The BED format used by UCSC is as follows:

Gene Predictions (Extended)

The following definition is used for extended gene prediction tables. In alternative-splicing situations, each transcript has a row in this table. The refGene table is an example of the genePredExt format.

```
table genePredExt
"A gene prediction with some additional info."
    (
    string name;        	"Name of gene (usually transcript_id from GTF)"
    string chrom;       	"Chromosome name"
    char[1] strand;     	"+ or - for strand"
    uint txStart;       	"Transcription start position"
    uint txEnd;         	"Transcription end position"
    uint cdsStart;      	"Coding region start"
    uint cdsEnd;        	"Coding region end"
    uint exonCount;     	"Number of exons"
    uint[exonCount] exonStarts; "Exon start positions"
    uint[exonCount] exonEnds;   "Exon end positions"
    int score;            	"Score"
    string name2;       	"Alternate name (e.g. gene_id from GTF)"
    string cdsStartStat; 	"Status of CDS start annotation (none, unknown, incomplete, or complete)"
    string cdsEndStat;   	"Status of CDS end annotation (none, unknown, incomplete, or complete)"
    lstring exonFrames; 	"Exon frame offsets {0,1,2}"
    )
```

*[[back-to-top](#top)]*  

## Create a multiFasta file with new genes/ORFs present as pseudo-contigs

* download the `hg38.2bit` file from the **[UCSC table bigzip folder](http://hgdownload.cse.ucsc.edu/goldenpath/hg38/bigZips/)**
* convert it to fasta with `twoBitToFa hg38.2bit hg38.fa`
* add the 4 fluorescent protein ORF sequences at the bottom of the hg38.fa file to create hg38_orfs.fa

```
>mTagBFP2_vect
ATGGTGTCTAAGGGCGAAGAGCTGATTAAGGAGAACATGCACATGAAGCTGTACATGGAGGGCACCGTGGACAACCATCACTTCAAGTGCACATCCGAGGGCGAAGGCAAGCCCTACGAGGGCACCCAGACCATGAGAATCAAGGTGGTCGAGGGCGGCCCTCTCCCCTTCGCCTTCGACATCCTGGCTACTAGCTTCCTCTACGGCAGCAAGACCTTCATCAACCACACCCAGGGCATCCCCGACTTCTTCAAGCAGTCCTTCCCTGAGGGCTTCACATGGGAGAGAGTCACCACATACGAAGACGGGGGCGTGCTGACCGCTACCCAGGACACCAGCCTCCAGGACGGCTGCCTCATCTACAACGTCAAGATCAGAGGGGTGAACTTCACATCCAACGGCCCTGTGATGCAGAAGAAAACACTCGGCTGGGAGGCCTTCACCGAGACGCTGTACCCCGCTGACGGCGGCCTGGAAGGCAGAAACGACATGGCCCTGAAGCTCGTGGGCGGGAGCCATCTGATCGCAAACGCCAAGACCACATATAGATCCAAGAAACCCGCTAAGAACCTCAAGATGCCTGGCGTCTACTATGTGGACTACAGACTGGAAAGAATCAAGGAGGCCAACAACGAAACCTACGTCGAGCAGCACGAGGTGGCAGTGGCCAGATACTGCGACCTCCCTAGCAAACTGGGGCACAAGCTTAATctcgagtag
>mClover3_vect
ATGGTGTCTAAGGGCGAGGAGCTGTTCACCGGGGTGGTGCCCATCCTGGTCGAGCTGGACGGCGACGTAAACGGCCACAAGTTCAGCGTCCGCGGCGAGGGCGAGGGCGATGCCACCAACGGCAAGCTGACCCTGAAGTTCATCTGCACCACCGGCAAGCTGCCCGTGCCCTGGCCCACCCTCGTGACCACCTTCGGCTACGGCGTGGCCTGCTTCAGCCGCTACCCCGACCACATGAAGCAGCACGACTTCTTCAAGTCCGCCATGCCCGAAGGCTACGTCCAGGAGCGCACCATCTCTTTCAAGGACGACGGTACCTACAAGACCCGCGCCGAGGTGAAGTTCGAGGGCGACACCCTGGTGAACCGCATCGAGCTGAAGGGCATCGACTTCAAGGAGGACGGCAACATCCTGGGGCACAAGCTGGAGTACAACTTCAACAGCCACTACGTCTATATCACGGCCGACAAGCAGAAGAACTGCATCAAGGCTAACTTCAAGATCCGCCACAACGTTGAGGACGGCAGCGTGCAGCTCGCCGACCACTACCAGCAGAACACCCCCATCGGCGACGGCCCCGTGCTGCTGCCCGACAACCACTACCTGAGCCATCAGTCCAAGCTGAGCAAAGACCCCAACGAGAAGCGCGATCACATGGTCCTGCTGGAGTTCGTGACCGCCGCCGGGATTACACATGGCATGGACGAGCTGTACAAGTAA
>mScarlet_vect
ATGGTGAGCAAGGGCGAGGCAGTGATCAAGGAGTTCATGCGGTTCAAGGTGCACATGGAGGGCTCCATGAACGGCCACGAGTTCGAGATCGAGGGCGAGGGCGAGGGCCGCCCCTACGAGGGCACCCAGACCGCCAAGCTGAAGGTGACCAAGGGTGGCCCCCTGCCCTTCTCCTGGGACATCCTGTCCCCTCAGTTCATGTACGGCTCCAGGGCCTTCACCAAGCACCCCGCCGACATCCCCGACTACTATAAGCAGTCCTTCCCCGAGGGCTTCAAGTGGGAGCGCGTGATGAACTTCGAGGACGGCGGCGCCGTGACCGTGACCCAGGACACCTCCCTGGAGGACGGCACCCTGATCTACAAGGTGAAGCTCCGCGGCACCAACTTCCCTCCTGACGGCCCCGTAATGCAGAAGAAGACAATGGGCTGGGAAGCGTCCACCGAGCGGTTGTACCCCGAGGACGGCGTGCTGAAGGGCGACATTAAGATGGCCCTGCGCCTGAAGGACGGCGGCCGCTACCTGGCGGACTTCAAGACCACCTACAAGGCCAAGAAGCCCGTGCAGATGCCCGGCGCCTACAACGTCGACCGCAAGTTGGACATCACCTCCCACAACGAGGACTACACCGTGGTGGAACAGTACGAACGCTCCGAGGGCCGCCACTCCACCGGCGGCATGGACGAGCTGTACAAGTAA
>eGFP_vect
ATGGTGAGCAAGGGCGAGGAGCTGTTCACCGGGGTGGTGCCCATCCTGGTCGAGCTGGACGGCGACGTAAACGGCCACAAGTTCAGCGTGTCTGGCGAGGGCGAGGGCGATGCCACCTACGGCAAGCTGACCCTGAAGTTCATCTGCACCACCGGCAAGCTGCCCGTGCCCTGGCCCACCCTCGTGACCACCCTGACCTACGGCGTGCAGTGCTTCAGCCGCTACCCCGACCACATGAAGCAGCACGACTTCTTCAAGTCCGCCATGCCCGAAGGCTACGTCCAGGAGCGCACCATCTTCTTCAAGGACGACGGCAACTACAAGACCCGCGCCGAGGTGAAGTTCGAGGGCGACACCCTGGTGAACCGCATCGAGCTGAAGGGCATCGACTTCAAGGAGGACGGCAACATCCTGGGGCACAAGCTGGAGTACAACTACAACAGCCACAACGTCTATATCATGGCCGACAAGCAGAAGAACGGCATCAAGGCGAACTTCAAGATCCGCCACAACATCGAGGACGGCAGCGTGCAGCTCGCCGACCACTACCAGCAGAACACCCCCATCGGCGACGGCCCCGTGCTGCTGCCCGACAACCACTACCTGAGCACCCAGTCCGCCCTGAGCAAAGACCCCAACGAGAAGCGCGATCACATGGTCCTGCTGGAGTTCGTGACCGCCGCCGGGATCACTCTCGGCATGGACGAGCTGTACAAGTAA
```

```
cp hg38.fa hg38_FPs.fa
cat reporter_orfs.fa | fold -w50 >> hg38_FPs.fa
```

* create a .2bit version

```
faToTwoBit hg38_FPs.fa hg38_FPs.2bit -ignoreDups
```

* create a new Bowtie index for the edited reference genome (here using 8 threads for speedup, this can take up to 1h!)

```
bowtie-build --threads 8 hg38_FPs.fa hg38_FPs
```

## Create a new gene_table for the reporters

The sequences are in fact the ORFs of each reporter from ATG to stop codon

```
name    chrom   strand  txStart txEnd   cdsStart        cdsEnd  exonCount       exonStarts      exonEnds        score   name2   cdsStartStat    cdsEndStat      exonFrames
mClover3_ORF    mClover3_vect   +       0       720     0       717     1       0,      720,    0       mClover3        cmpl    cmpl    0,
mTagBFP2_ORF    mTagBFP2_vect   +       0       720     0       717     1       0,      720,    0       mTagBFP2        cmpl    cmpl    0,
mScarlet_ORF    mScarlet_vect   +       0       699     0       696     1       0,      699,    0       mScarlet        cmpl    cmpl    0,
eGFP_ORF        eGFP_vect       +       0       720     0       717     1       0,      720,    0       eGFP    cmpl    cmpl    0,
```

* add this table (without the header row) at the bottom of the `hg38.gene_table` to create `hg38_FPs.gene_table` (**Note:** check that the columns are matching between tables)

```
cp hg38.gene_table hg38_FPs.gene_table
grep -v "^name" reporters_noNs.gene_table >> hg38_FPs.gene_tabl
```

*[[back-to-top](#top)]*  

## Run chopchop prediction

A bash script `run_chopchop_insideout.sh` was designed to run chopchop.py with settings similar to those applied under the web version. The results for the four ORF's are reproduced below.

### ChopChop command line arguments for ONT enrichment

```
primer3args='PRODUCT_SIZE_MIN=150,PRODUCT_SIZE_MAX=290,PRIMER_MIN_SIZE=18,PRIMER_MAX_SIZE=25,PRIMER_OPT_SIZE=22,PRIMER_MIN_TM=57,PRIMER_MAX_TM=63,PRIMER_OPT_TM=60'
backbone="AGGCTAGTCCGT"
scoring="DOENCH_2016"

# run parameters
target=<your target region>; # example: eGFP:0-720
refg=<your reference index prefix>
pfx=${refg//\:/_}_results

chopchop.py \
		--jsonVisualize \
		--MODE 1 \
		--PAM NGG \
		--maxMismatches 3 \
		--guideSize 20 \
		--padSize 0 \
		-scoringMethod ${scoring} \
		--fivePrimeEnd NN \
		--backbone ${backbone} \
		--target WHOLE \
		--enzymeCo N \
		--minResSiteLen 4 \
		--primer3options ${primer3args} \
		--guidePadding 20 \
		--BED \
		--GenBank \
		--offtargetsTable \
		--filterGCmin 20 \
		--filterGCmax 80 \
		--filterSelfCompMax 0 \
		--consensusUnion \
		--outputDir ${pfx} \
		--genome ${refg} \
		--targets ${target} \
		> ${pfx}/results.txt \
		2> ${pfx}/python.err
```

### results for the four fluorescent protein ORFs

```
(chopchop) $ run_chopchop_insideout.sh -r eGFP_vect:1000-1720 -g hg38_orfs
# searching for guides
# => found 87 candidates of which :
# - 40 minus-strand HQ hits
# - 34 plus-strandHQ hits

(chopchop) $ run_chopchop_insideout.sh -r mClover3_vect:1000-1720 -g hg38_orfs
# searching for guides
# => found 78 candidates of which :
# - 36 minus-strand HQ hits
# - 34 plus-strand HQ hits

(chopchop) $ run_chopchop_insideout.sh -r mScarlet_vect:1000-1699 -g hg38_orfs
# searching for guides
# => found 83 candidates of which :
# - 21 minus-strand HQ hits
# - 37 plus-strand HQ hits

(chopchop) $ run_chopchop_insideout.sh -r mTagBFP2_vect:1000-1720 -g hg38_orfs
# searching for guides
# => found 68 candidates of which :
# - 19 minus-strand HQ hits
# - 34 plus-strand HQ hits
```