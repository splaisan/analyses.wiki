# Aim

Prepare a public dataset for use in IPA during a series of online IPA introductory webinars

# Workflow

*[[back-to-top](#top)]* 

We chose to work with known GEO data previously used to prepare RNASeq training and analyzed with DESeq2. The analysis was repeated in RStudio using the attached script to produce up-to-date DE datasets ready for upload to IPA.

A number of additional subsets were prepared in order to test the robustness of IPA for missing or partial data and can be reproduced by using the initial file and attached code.

Finally, the slides used during the sessions are uploaded here and can be viewed to estimate the session content.

# Results

Disclaimer: Although this study is based on a single dataset of good technical quality, it is however not meant as a general demonstration.

We were surprised and happy to see that using partial data, obtained after sampling a complete RNASeq dataset, still led to a very similar outcome when performing IPA 'core analyses'. This robustness is in favour of using IPA for biological interpretation of (semi/) high-throughput data even where the applied technology is limited in penetrance or depth like it is the case for proteomics or current state of single-cell sequencing.

When excessive cutoff was applied, or when the depth of the technology would lead to losing more than 30% of the differentially expressed transcriptome, 'disease and functions' and 'canonical pathways' were the first IPA features to suffer from sampling. Other features remained quite robust although they started to loose a number of annotations.

Finally, the use of the IPA 'Analysis Match' resource confirmed that all filtered datasets remained very similar to other public datasets (including the same GEO dataset analysed by OmicSoft) and that all top ranked datasets shared either tissue and/or experimental conditions with our data; thereby confirming that the underlying biology is captured by IPA regardless of the completeness of the data provided for core analysis.

This study was performed to convince potential IPA users of the validity of the tool and to demonstrate that a reasonably well thought filtering of the data and review of several independent core analyses can be done easily and the results can be trusted.

Happy IPA analysis!

REM: In order to obtain more information about Ingenuity Pathway, please **[contact Qiagen](https://digitalinsights.qiagen.com/products-overview/discovery-insights-portfolio/analysis-and-visualization/qiagen-ipa/)**. 

# Training slides (download links)

* **[Main presentation](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/IPA_Training_JuneJuly2020.pdf)**
* **[Robustness analysis - part 1](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/IPA_Training_JuneJuly2020_robustness_part1.pdf)**
* **[Robustness analysis - part 2](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/IPA_Training_JuneJuly2020_robustness_part2.pdf)**

# Data preparation

*[[back-to-top](#top)]* 

The data chosen for this training comes from the NCBI GEO accesion **[GSE52778](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE52778)** and was published by **<i>[Himes BE, 2014](https://www.ncbi.nlm.nih.gov/pubmed?LinkName=gds_pubmed&from_uid=200052778)</i>**

## Metadata

*[[back-to-top](#top)]* 

The following metadata file was prepared in order to annotate and prepare the DESeq2 analysis

<details>
<summary>Show Table</summary>

| run_accession | read_count | samples           | cells   | treatment |
|---------------|------------|-------------------|---------|-----------|
| SRR1039508    | 22935521   | N61311_untreated  | N61311  | untreated |
| SRR1039509    | 21155707   | N61311_Dex        | N61311  | Dex       |
| SRR1039510    | 22852619   | N61311_Alb        | N61311  | Alb       |
| SRR1039511    | 21938637   | N61311_Alb_Dex    | N61311  | Alb_Dex   |
| SRR1039512    | 28136282   | N052611_untreated | N052611 | untreated |
| SRR1039513    | 43356464   | N052611_Dex       | N052611 | Dex       |
| SRR1039514    | 40021727   | N052611_Alb       | N052611 | Alb       |
| SRR1039515    | 29454748   | N052611_Alb_Dex   | N052611 | Alb_Dex   |
| SRR1039516    | 30043024   | N080611_untreated | N080611 | untreated |
| SRR1039517    | 34298260   | N080611_Dex       | N080611 | Dex       |
| SRR1039518    | 30441200   | N080611_Alb       | N080611 | Alb       |
| SRR1039519    | 31533740   | N080611_Alb_Dex   | N080611 | Alb_Dex   |
| SRR1039520    | 34575286   | N061011_untreated | N061011 | untreated |
| SRR1039521    | 41152075   | N061011_Dex       | N061011 | Dex       |
| SRR1039522    | 28406812   | N061011_Alb       | N061011 | Alb       |
| SRR1039523    | 31099538   | N061011_Alb_Dex   | N061011 | Alb_Dex   |

</details>

the file 'GSE52778_metadata.txt' can be loaded from the [following file](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/GSE52778_metadata.txt)

The raw gene counts required to run the R code below can be obtained from GEO or from our own copy hosted **[here](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/htseq_counts.zip)**

## R code to perform de-novo analysis of the GSE52778 dataset

*[[back-to-top](#top)]* 

The code below was largely inspired by the **[DESeq2 vignette](http://www.bioconductor.org/packages/release/bioc/html/DESeq2.html)** and is provided as-is.

The analysis done here only applies to the control and dexamethasone samples chosen to define a single contrast Dex/Cont.

<details>
<summary>Show code</summary>

```
## ---- results='hide', message=FALSE, warning=FALSE--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
library("DESeq2")
library("ggplot2")
library("vsn")
library("RColorBrewer")
library("gplots")
library("openxlsx")


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# please adapt this location to match your own environment
basedir <- <define your working directory here>
setwd(basedir)

# load metadata
metadata <- read.table(paste(basedir, "GSE52778_metadata.txt", sep="/"), header = TRUE)
metadata$sampleFiles <- paste( metadata$run_accession, "_all_counts.txt", sep="")

# restrict to untreated and Dex samples
selectedRows <- metadata[grep("untreated|^Dex", metadata$treatment), ]

sampleTable <- data.frame(sampleName = selectedRows$run_accession,
  fileName = selectedRows$sampleFiles,
  cells = selectedRows$cells,
  treatment = selectedRows$treatment)

sampleTable


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# point directory to the folder containing the htseq count files
# directory <- "/work/TUTORIALS/NGS_RNASeqDE-training2015/htseq_counts"
directory <- paste(basedir, "htseq_counts", sep="/")
  
dds <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,
                                  directory = directory,
                                  design = ~ cells + treatment)

# review the object
dds

# column information
colData(dds)

# relevel to get untreated as reference
dds$treatment <- relevel(dds$treatment, "untreated")


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# run the combined DESeq2 analysis
dds <- DESeq(dds, betaPrior=TRUE)

# estimating size factors
# estimating dispersions
# gene-wise dispersion estimates
# mean-dispersion relationship
# final dispersion estimates
# fitting model and testing

# Dispersion plot and fitting alternatives
plotDispEsts(dds)

# get size factors used for normalization
sizeFactors(dds)

# store results into a new object
res <- results(dds)
head(res)

# reorder the results by decreasing significance
resOrdered <- res[order(res$padj),]

# inspect
head(resOrdered)

# We can summarize some basic tallies using the summary function.
summary(res)

## being more stringent
summary(res, alpha=0.01)


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# keep only data with computed pval
resFilt <- res[!is.na(res$pvalue),]

# order data by increasing pval
orderInPlot <- order(resFilt$pvalue)

# filter to show only top
showInPlot <- (resFilt$pvalue[orderInPlot] <= 0.08)

# set significance level for testing
alpha <- 0.1

{
  plot(seq(along=which(showInPlot)), resFilt$pvalue[orderInPlot][showInPlot],
     pch=".", xlab = expression(rank(p[i])), ylab=expression(p[i]))

# add limit
abline(a=0, b=alpha/length(resFilt$pvalue), col="red3", lwd=2)
}


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# current results
head(res, 4)

# keep only data with computed pval
resFilt <- res[!is.na(res$pvalue),]

head(resFilt, 4)

# MA-plot
# legend: Points will be colored red if the adjusted p value is less than 0.1. Points which fall out of the window are plotted as open triangles pointing either up or down.

# plots for DESeq transformed data
plotMA(res, main="MAplot after DESeq2 analysis", ylim=c(-2,2))

# A column lfcMLE with the unshrunken maximum likelihood estimate (MLE) for the log2 fold change will be added with an additional argument to results:
resMLE <- results(dds, addMLE=TRUE)
head(resMLE, 4)

# significant calls
# keep only data with computed pval
resMLEFilt <- resMLE[!is.na(resMLE$pvalue),]
resMLESig <- subset(resMLEFilt, resMLEFilt$padj<0.1)
  
# plotMA with unshrunken values
{
  plot(log(resMLEFilt$baseMean, 10), resMLEFilt$lfcMLE,
     ylim=c(-6,6),
     xlab="mean expression",
     ylab="log fold change (no shrinkage)",
     pch=20,
     col="grey1",
     cex=0.25,
     main="MA-plot without shrinkage (padj<0.1)")

# color significant
points(log(resMLESig$baseMean,10), resMLESig$lfcMLE,
       col="red",
       pch=20,
       cex=0.25)

# add limit
abline(a=0, b=alpha/length(resFilt$pvalue), col="red1", lwd=2)
}

# SAME using built in capabilities of DESeq2
resNoPrior <- DESeq(dds, betaPrior=FALSE)
plotMA(resNoPrior, main="MAplot after DESeq2 analysis without priors", 
       ylim=c(-2,2))


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# simple plot for the best scoring gene (based on padj)
onegene <- rownames(res)[which.min(res$padj)]

plotCounts(dds, gene=which.min(res$padj), intgroup="treatment", main=onegene)

plotCounts(dds, gene=which.min(res$padj), intgroup="cells", main=onegene)

plotCounts(dds, gene="ENSG00000000938", intgroup="treatment", main="ENSG00000000938")

# nicer version using ggplot2
#library("ggplot2")
d <- plotCounts(dds,
                gene=which.min(res$padj),
                intgroup="treatment",
                main=onegene,
                returnData=TRUE)

ggplot(d, aes(x=treatment, y=count)) +
  geom_point(position=position_jitter(w=0.1,h=0)) +
  scale_y_log10(breaks=c(25,100,400)) +
  labs(title=onegene)


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
mcols(res)$description

# [1] "mean of normalized counts for all samples"
# [2] "log2 fold change (MAP): treatment Dex vs untreated"
# [3] "standard error: treatment Dex vs untreated"
# [4] "Wald statistic: treatment Dex vs untreated"
# [5] "Wald test p-value: treatment Dex vs untreated"
# [6] "BH adjusted p-values"


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
write.csv(as.data.frame(resOrdered), row.names = TRUE, file="Dex_vs_untreated_results.csv")

# write in excel format
write.xlsx(as.data.frame(resOrdered), row.names = TRUE, asTable = TRUE, file="Dex_vs_untreated_results.xlsx")

# count with two cutoffs
print("# rows with abs(LFC) >=1")
table(abs(resOrdered$log2FoldChange)>=1)

print("# rows with padj<0.05")
table(resOrdered$padj<0.001)

table( ( abs(resOrdered$log2FoldChange)>=1) & (resOrdered$padj<0.001) )

# extract significant subset for padj<0.001
resSig <- subset(resOrdered, padj < 0.001)

# preview results
resSig

# get dimentions
dim(resSig)

# plot distribution of LFC in this subset
hist(resSig$log2FoldChange,
     xlim=c(-6,6),
     breaks=20,
     main="LFC distribution for genes with padj<0.1")

hist(res$log2FoldChange,
     xlim=c(-6,6),
     breaks=20,
     main="LFC distribution for all genes")

# volcano for the subset (using small dots)
plot(resSig$log2FoldChange, 1-resSig$padj,
     xlim=c(-6,6),
     main="volcano plot for genes with padj<0.001",
     pch=20,
     cex=0.25)

plot(res$log2FoldChange, 1-res$padj,
     xlim=c(-6,6),
     main="volcano plot for all genes",
     pch=20,
     cex=0.25)

# find the most affected genes
print("# rows with abs(LFC) >=2 AND padj<0.001")
table( (abs(resOrdered$log2FoldChange)>=2 & resOrdered$padj<0.001) )

# make this a new table
resEffectSig <- subset(resOrdered, ( abs(resOrdered$log2FoldChange)>=2 & padj < 0.001 ))
dim(resEffectSig)

# plot distribution of LFC in this subset
hist(resEffectSig$log2FoldChange,
     xlim=c(-6,6),
     breaks=20,
     main="LFC distribution for genes with |LFC|>=2 & padj<0.001")

# volcano for the subset
plot(resEffectSig$log2FoldChange, 1-resEffectSig$padj,
     xlim=c(-6,6),
     main="volcano plot for genes with |LFC|>=2 & padj<0.01",
     pch=20,
     cex=0.5)


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# extracting average values
meanval <- assays(dds)[["mu"]]
head(meanval)

# extractiong Cook distance values
cookdist <- assays(dds)[["cooks"]]
head(cookdist)


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Regularized log transformation
rld <- rlog(dds)
rld

# Variance stabilizing transformation
vsd <- varianceStabilizingTransformation(dds)
vsd

# create matrix for saving or further use
rlogMat <- assay(rld)
head(rlogMat)

# create matrix for saving or further use
vstMat <- assay(vsd)
head(vstMat)


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# library("vsn")
par(mfrow=c(1,3))
notAllZero <- (rowSums(counts(dds))>0)
meanSdPlot(log2(counts(dds,normalized=TRUE)[notAllZero,] + 1), main="log2 tranformation")
meanSdPlot(assay(rld[notAllZero,]), main="Regularized log transformation")
meanSdPlot(assay(vsd[notAllZero,]), main="Variance stabilizing transformation")

# legend: Standard deviation over mean. Per-gene standard deviation (taken across samples), against the rank of the mean, for the shifted logarithm log2(n + 1) (left), the regularized log transfor- mation (center) and the variance stabilizing transformation (right).


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
#library("RColorBrewer")
#library("gplots")

# color palette
hmcol <- colorRampPalette(brewer.pal(9, "GnBu"))(100)

# select top 20 genes
n=20
select <- order(rowMeans(counts(dds,normalized=TRUE)), decreasing=TRUE)[1:n]

# show from counts
heatmap.2(counts(dds,normalized=TRUE)[select,],
          col = hmcol,
          Rowv = FALSE,
          Colv = FALSE,
          scale="none",
          dendrogram="none",
          trace="none",
          margin=c(10,6)
          )
# show from Regularized log transformation
heatmap.2(assay(rld)[select,],
          col = hmcol,
          Rowv = FALSE,
          Colv = FALSE,
          scale="none",
          dendrogram="none",
          trace="none",
          margin=c(10, 6)
          )

# show from Variance stabilizing transformation
heatmap.2(assay(vsd)[select,],
          col = hmcol,
          Rowv = FALSE,
          Colv = FALSE,
          scale="none",
          dendrogram="none",
          trace="none",
          margin=c(10, 6)
          )

# show from Variance stabilizing transformation with sample clustering
heatmap.2(assay(vsd)[select,],
          col = hmcol,
          Rowv = FALSE,
          Colv = TRUE,
          scale="none",
          dendrogram="column",
          trace="none",
          margin=c(10, 6)
          )


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# we need to transpose the data first with t()
distsRL <- dist(t(assay(rld)))

# store in to matrix
mat <- as.matrix(distsRL)

# rename samples
rownames(mat) <- colnames(mat) <- with(colData(dds),
          paste(treatment, cells, sep=" : "))

# cluster pairwise
hc <- hclust(distsRL)

# plot heatmap
heatmap.2(mat,
          Rowv=as.dendrogram(hc),
          symm=TRUE,
          trace="none",
          col = rev(hmcol),
          margin=c(13, 13)
          )


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# simple plot without grouping
plotPCA(rld, intgroup=c("treatment", "cells"))

# It is also possible to customize the PCA plot using the ggplot function.
data <- plotPCA(rld, intgroup=c("treatment", "cells"), returnData=TRUE)
percentVar <- round(100 * attr(data, "percentVar"))

ggplot(data, aes(PC1, PC2, color=treatment, shape=cells)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ", percentVar[1], "% variance")) +
  ylab(paste0("PC2: ", percentVar[2], "% variance"))


## ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# create a new object without priors
ddsNoPrior <- DESeq(dds, betaPrior=FALSE)

# compute four tests
resGA <- results(dds, lfcThreshold=.5, altHypothesis="greaterAbs")
resLA <- results(ddsNoPrior, lfcThreshold=.5, altHypothesis="lessAbs")
resG <- results(dds, lfcThreshold=.5, altHypothesis="greater")
resL <- results(dds, lfcThreshold=.5, altHypothesis="less")

# plot MA for each test
par(mfrow=c(2,2),mar=c(2,2,1,1))
yl <- c(-2.5,2.5)

{
  plotMA(resGA, ylim=yl)
abline(h=c(-.5,.5),col="dodgerblue",lwd=2)
}

{
plotMA(resLA, ylim=yl)
abline(h=c(-.5,.5),col="dodgerblue",lwd=2)
}

{
plotMA(resG, ylim=yl)
abline(h=.5,col="dodgerblue",lwd=2)
}

{
plotMA(resL, ylim=yl)
abline(h=-.5,col="dodgerblue",lwd=2)
}


## ---- eval=TRUE-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
sessionInfo()
```

</details>

This code was used in Rmd format to produce a full report 'SRP033351-DESeq2_analysis.pdf' attached **[here](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/SRP033351-DESeq2_analysis.pdf)**

The full DESeq2 results in excel format ('GSE52778_deseq2_table.xlsx') have been put for your convenience [here](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/GSE52778_deseq2_table.xlsx)


## R code to prepare subsamples from the full DESeq2 results

*[[back-to-top](#top)]*

This second code start where the above one ended and creates 10 subset 30% of the full data as well as filtered subset based on, the mean expression level of all genes in the full dataset. Each of these subsets is saved to a separate excel file copied [here](https://github.com/splaisan/analyses/tree/master/uploads/IPA_training/30pcsamples).

Additional subsets were prepared by keeping only the top 5000, 10000, or 15000 highest expressed genes from the complete file and stored in a [second excel file 'GSE52778_deseq2_random.xlsx'](https://raw.githubusercontent.com/splaisan/analyses/master/uploads/IPA_training/GSE52778_deseq2_random.xlsx).

These different subsets, saved as excel files, were uploaded to IPA to perform robustness tests based on core analyses.

<details>
<summary>Show code</summary>

```
library("dplyr")
library("openxlsx")
library("reshape")
library("ggplot2")
library("dplyr")

setwd("/Users/u0002316/Desktop/GSE52778")
full <- read.xlsx("GSE52778_deseq2_table.xlsx")

#keep only useful columns
dat <- full[,c(1,2,3,7)]

# keep only expressed
dat <- dat[dat$baseMean>0,]
dat$padj[is.na(dat$padj)] <- 1

dat[abs(dat$log2FoldChange)>1 & dat$padj<0.001, 'sig'] <- "DE"
dat[is.na(dat$sig),'sig'] <- "not-DE"

de <- dat %>% filter(sig == "DE")

# some plots
ggplot(dat, aes(x=log2FoldChange, y=10^-padj)) +
  geom_point(size=1, shape=20) +
  xlim(-4,4) +
  theme_bw()
  
ggplot(dat, aes(x=log(baseMean,10))) +
  geom_histogram(aes(y=..count..), colour="black", fill="white", binwidth = 0.1) +
  geom_density(alpha=.2, fill="#FF6666") +
  xlab("mean expression (log10") +
  theme_bw()

# sort by baseMean decreasing
dat <- dat[order(dat$baseMean, decreasing = TRUE),]

# top 5000 expressed genes
top5000 <- dat[1:5000,]
min5000 <- min(top5000$baseMean)
colnames(top5000) <- c("ENSGID","baseMean_5k","log2FoldChange_5k","padj_5k")

ggplot(top5000, aes(x=log2FoldChange_5k, y=10^-padj_5k)) +
  geom_point(size=1, shape=20) +
  xlim(-4,4) +
  theme_bw()

# top 10000 expressed genes
top10000 <- dat[1:10000,]
min10000 <- min(top10000$baseMean)
colnames(top10000) <- c("ENSGID","baseMean_10k","log2FoldChange_10k","padj_10k")

ggplot(top10000, aes(x=log2FoldChange_10k, y=10^-padj_10k)) +
  geom_point(size=1, shape=20) +
  xlim(-4,4) +
  theme_bw()

# top 15000 expressed genes
top15000 <- dat[1:15000,]
min15000 <- min(top15000$baseMean)
colnames(top15000) <- c("ENSGID","baseMean_15k","log2FoldChange_15k","padj_15k")

ggplot(top15000, aes(x=log2FoldChange_15k, y=10^-padj_15k)) +
  geom_point(size=1, shape=20) +
  xlim(-4,4) +
  theme_bw()

# plot together
ggplot(dat, aes(x=log(baseMean,10))) +
  geom_histogram(aes(y=..count..), colour="black", fill="white", binwidth = 0.1) +
  geom_density(alpha=.2, fill="#FF6666") +
  xlab("mean expression (log10") +
  geom_vline(xintercept = log(min5000,10), color = "red", size=1)  +
  geom_vline(xintercept = log(min10000,10), color = "blue", size=1)  +
  geom_vline(xintercept = log(min15000,10), color = "green", size=1) +
  theme_bw() +
  geom_histogram(data=de, aes(y=..count..), colour="black", fill="red", binwidth = 0.1)

# create 10 subsets of 30%
subsets <- list(dat, top15000, top10000, top5000)

for (iter in 1:10) {
  rnd <- as.data.frame(dat %>% slice_sample(prop=0.3))
  colnames(rnd) <- c("ENSGID", 
                     paste("baseMean","_s_", iter,sep=""), 
                     paste("log2FoldChange","_s_", iter,sep=""), 
                     paste("padj", "_s_", iter,sep=""))
  subsets[[iter+4]] <- rnd
}

# merge back to a dataframe
merged.data.frame = Reduce(function(...) merge(..., by="ENSGID", all=T), subsets)
colnames(merged.data.frame)

write.xlsx(x=merged.data.frame, file="GSE52778_deseq2_random.xlsx")
```
</details>

## 

*[[back-to-top](#top)]*