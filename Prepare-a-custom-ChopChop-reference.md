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
pip install pickle-mixin
```

**Note:** Two libraries: `pickle` and `MySQLdb`, reported in the chopchop page, were not found. Picke is absent in my environment. 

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
* add these sequences at the bottom of the hg38.fa file to create hg38_orfs.fa

```
>mTagBFP2_vect
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
ATGGTGTCTAAGGGCGAAGAGCTGATTAAGGAGAACATGCACATGAAGCTGTACATGGAGGGCACCGTGGACAACCATCACTTCAAGTGCACATCCGAGGGCGAAGGCAAGCCCTACGAGGGCACCCAGACCATGAGAATCAAGGTGGTCGAGGGCGGCCCTCTCCCCTTCGCCTTCGACATCCTGGCTACTAGCTTCCTCTACGGCAGCAAGACCTTCATCAACCACACCCAGGGCATCCCCGACTTCTTCAAGCAGTCCTTCCCTGAGGGCTTCACATGGGAGAGAGTCACCACATACGAAGACGGGGGCGTGCTGACCGCTACCCAGGACACCAGCCTCCAGGACGGCTGCCTCATCTACAACGTCAAGATCAGAGGGGTGAACTTCACATCCAACGGCCCTGTGATGCAGAAGAAAACACTCGGCTGGGAGGCCTTCACCGAGACGCTGTACCCCGCTGACGGCGGCCTGGAAGGCAGAAACGACATGGCCCTGAAGCTCGTGGGCGGGAGCCATCTGATCGCAAACGCCAAGACCACATATAGATCCAAGAAACCCGCTAAGAACCTCAAGATGCCTGGCGTCTACTATGTGGACTACAGACTGGAAAGAATCAAGGAGGCCAACAACGAAACCTACGTCGAGCAGCACGAGGTGGCAGTGGCCAGATACTGCGACCTCCCTAGCAAACTGGGGCACAAGCTTAATctcgagtag
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
>mClover3_vect
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
ATGGTGTCTAAGGGCGAGGAGCTGTTCACCGGGGTGGTGCCCATCCTGGTCGAGCTGGACGGCGACGTAAACGGCCACAAGTTCAGCGTCCGCGGCGAGGGCGAGGGCGATGCCACCAACGGCAAGCTGACCCTGAAGTTCATCTGCACCACCGGCAAGCTGCCCGTGCCCTGGCCCACCCTCGTGACCACCTTCGGCTACGGCGTGGCCTGCTTCAGCCGCTACCCCGACCACATGAAGCAGCACGACTTCTTCAAGTCCGCCATGCCCGAAGGCTACGTCCAGGAGCGCACCATCTCTTTCAAGGACGACGGTACCTACAAGACCCGCGCCGAGGTGAAGTTCGAGGGCGACACCCTGGTGAACCGCATCGAGCTGAAGGGCATCGACTTCAAGGAGGACGGCAACATCCTGGGGCACAAGCTGGAGTACAACTTCAACAGCCACTACGTCTATATCACGGCCGACAAGCAGAAGAACTGCATCAAGGCTAACTTCAAGATCCGCCACAACGTTGAGGACGGCAGCGTGCAGCTCGCCGACCACTACCAGCAGAACACCCCCATCGGCGACGGCCCCGTGCTGCTGCCCGACAACCACTACCTGAGCCATCAGTCCAAGCTGAGCAAAGACCCCAACGAGAAGCGCGATCACATGGTCCTGCTGGAGTTCGTGACCGCCGCCGGGATTACACATGGCATGGACGAGCTGTACAAGTAA
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
>mScarlet_vect
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
ATGGTGAGCAAGGGCGAGGCAGTGATCAAGGAGTTCATGCGGTTCAAGGTGCACATGGAGGGCTCCATGAACGGCCACGAGTTCGAGATCGAGGGCGAGGGCGAGGGCCGCCCCTACGAGGGCACCCAGACCGCCAAGCTGAAGGTGACCAAGGGTGGCCCCCTGCCCTTCTCCTGGGACATCCTGTCCCCTCAGTTCATGTACGGCTCCAGGGCCTTCACCAAGCACCCCGCCGACATCCCCGACTACTATAAGCAGTCCTTCCCCGAGGGCTTCAAGTGGGAGCGCGTGATGAACTTCGAGGACGGCGGCGCCGTGACCGTGACCCAGGACACCTCCCTGGAGGACGGCACCCTGATCTACAAGGTGAAGCTCCGCGGCACCAACTTCCCTCCTGACGGCCCCGTAATGCAGAAGAAGACAATGGGCTGGGAAGCGTCCACCGAGCGGTTGTACCCCGAGGACGGCGTGCTGAAGGGCGACATTAAGATGGCCCTGCGCCTGAAGGACGGCGGCCGCTACCTGGCGGACTTCAAGACCACCTACAAGGCCAAGAAGCCCGTGCAGATGCCCGGCGCCTACAACGTCGACCGCAAGTTGGACATCACCTCCCACAACGAGGACTACACCGTGGTGGAACAGTACGAACGCTCCGAGGGCCGCCACTCCACCGGCGGCATGGACGAGCTGTACAAGTAA
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
>eGFP_vect
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
ATGGTGAGCAAGGGCGAGGAGCTGTTCACCGGGGTGGTGCCCATCCTGGTCGAGCTGGACGGCGACGTAAACGGCCACAAGTTCAGCGTGTCTGGCGAGGGCGAGGGCGATGCCACCTACGGCAAGCTGACCCTGAAGTTCATCTGCACCACCGGCAAGCTGCCCGTGCCCTGGCCCACCCTCGTGACCACCCTGACCTACGGCGTGCAGTGCTTCAGCCGCTACCCCGACCACATGAAGCAGCACGACTTCTTCAAGTCCGCCATGCCCGAAGGCTACGTCCAGGAGCGCACCATCTTCTTCAAGGACGACGGCAACTACAAGACCCGCGCCGAGGTGAAGTTCGAGGGCGACACCCTGGTGAACCGCATCGAGCTGAAGGGCATCGACTTCAAGGAGGACGGCAACATCCTGGGGCACAAGCTGGAGTACAACTACAACAGCCACAACGTCTATATCATGGCCGACAAGCAGAAGAACGGCATCAAGGCGAACTTCAAGATCCGCCACAACATCGAGGACGGCAGCGTGCAGCTCGCCGACCACTACCAGCAGAACACCCCCATCGGCGACGGCCCCGTGCTGCTGCCCGACAACCACTACCTGAGCACCCAGTCCGCCCTGAGCAAAGACCCCAACGAGAAGCGCGATCACATGGTCCTGCTGGAGTTCGTGACCGCCGCCGGGATCACTCTCGGCATGGACGAGCTGTACAAGTAA
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN
```

**Note**: I added 200 N's both in front and after each sequence after discovering that chopchop cannot address the first/last 80+ nucleotides of a target sequence (**[ref](https://bitbucket.org/valenlab/chopchop/issues/7/errors-creating-custom-reference-genome)**).

```
cp hg38.fa hg38_orfs.fa
cat reporters.fa | fold -w50 >> hg38_orfs.fa
```

* create a .2bit version

```
faToTwoBit hg38_orfs.fa hg38_orfs.2bit -ignoreDups
```

* create a new Bowtie index for the edited reference genome (here using 8 threads for speedup, this can take up to 1h!)

```
bowtie-build --threads 8 hg38_orfs.fa hg38_orfs
```

## Create a new gene_table for the reporters

The sequences are in fact the ORFs of each reporter from ATG to stop codon

```
mClover3_ORF    mClover3_vect   +       0       720     0       717     1       0,      720,    0       mClover3        cmpl    cmpl    0,
mTagBFP2_ORF    mTagBFP2_vect   +       0       720     0       717     1       0,      720,    0       mTagBFP2        cmpl    cmpl    0,
mScarlet_ORF    mScarlet_vect   +       0       699     0       696     1       0,      699,    0       mScarlet        cmpl    cmpl    0,
eGFP_ORF        eGFP_vect       +       0       720     0       717     1       0,      720,    0       eGFP    cmpl    cmpl    0,

name    chrom   strand  txStart txEnd   cdsStart        cdsEnd  exonCount       exonStarts      exonEnds        score   name2   cdsStartStat    cdsEndStat      exonFrames
mClover3        mClover3_vect   +       200     920     200     917     1       200,    920,    0       mClover3        cmpl    cmpl    0,
mTagBFP2        mTagBFP2_vect   +       200     920     200     917     1       200,    920,    0       mTagBFP2        cmpl    cmpl    0,
mScarlet        mScarlet_vect   +       200     899     200     896     1       200,    899,    0       mScarlet        cmpl    cmpl    0,
eGFP    eGFP_vect       +       200     920     200     917     1       200,    920,    0       eGFP_ORF        0       cmpl    cmpl    0,
```

* add this table at the bottom of the `hg38.gene_table` to create `hg38_orfs.gene_table` (**Note:** check that the columns are matching between tables)

```
cp hg38.gene_table hg38_orfs.gene_table
cat reporters.gene_table >> hg38_orfs.gene_table
```

*[[back-to-top](#top)]*  

