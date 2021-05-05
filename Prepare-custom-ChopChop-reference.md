**[ChopChop V3](http://doi.org/10.1093/nar/gkz365)** can be used [online](https://chopchop.cbu.uib.no/) for standard genomes but when yours is absent, confidential, or just *too exotic*, you are left with no other solution than creating your own **ChopChop** reference data using a **[local ChopChop installation](https://bitbucket.org/valenlab/chopchop/src/master/)**.

The protocol below was used to add four reporter genes (ORF's) to the **human hg38 assembly** with as aim to predict scRNA guides and order them from **[IDT](https://eu.idtdna.com/site/order/designtool/index/CRISPR_CUSTOM)**.

The ORF's were extracted from _[addgene vectors](https://www.addgene.org/collections/)_ and retroviruses and the remaining of the sequences present in these constructs was purposely ignored so that we design universal guides applicable to any transgene product using one or more of these reporters.

You can adapt easily the following code to replace the reporters by your own.

