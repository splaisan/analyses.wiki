**[ChopChop V3](http://doi.org/10.1093/nar/gkz365)** can be used [online](https://chopchop.cbu.uib.no/) for standard genomes but when yours is absent, confidential, or just *too exotic*, you are left with no other solution than creating your own **ChopChop** reference data using a **[local ChopChop installation](https://bitbucket.org/valenlab/chopchop/src/master/)**.

The protocol below was used to add four reporter genes (ORF's) to the **human hg38 assembly** with as aim to predict scRNA guides and order them from **[IDT](https://eu.idtdna.com/site/order/designtool/index/CRISPR_CUSTOM)**.

The ORF's were extracted from _[addgene vectors](https://www.addgene.org/collections/)_ and retroviruses and the remaining of the sequences present in these constructs was purposely ignored so that we design universal guides applicable to any transgene product using one or more of these reporters.

You can adapt easily the following code to replace the reporters by your own.

## Create a multiFasta file with new genes/ORFs

```


``
`



```
samtools view -F 14 -q 5 -h my_mappings_coordinate-sorted_rmdup.bam \
    | awk '$7 !~ /=/' \
    | samtools view -Sb - \
    | samtools sort - \
    > map_2_diff_chroms.bam
```

*[[back-to-top](#top)]*  

## Prepare the corresponding gene_table BED format annotation file

The Table format for the hg38 assembly is obtained from the _**[UCSC table browser](https://genome.ucsc.edu/cgi-bin/hgTables?hgsid=1102027271_LF2Qsr9a4pcUapIe9fVKlTX2nQdZ&clade=mammal&org=Human&db=hg38&hgta_group=genes&hgta_track=refSeqComposite&hgta_table=0&hgta_regionType=range&position=chrX%3A15%2C560%2C138-15%2C602%2C945&hgta_outputType=bed&hgta_outFileName=)**_ by selecting:

<img src="https://raw.githubusercontent.com/splaisan/analyses/master/pictures/ucsc_tables.png?raw=true" alt="UCSC" style="width: 600px;"/>

* mammal / human / hg38
* genes & gene predictions NCBI Refseq
* save to a local file as BED browser extensible format
* rename the file **hg38.gene_table**

The BED format used by UCSC is as follows:

<img src="https://raw.githubusercontent.com/splaisan/analyses/master/pictures/gene_table_BED_format.png?raw=true" alt="BED" style="width: 900px;"/>

*[[back-to-top](#top)]*  