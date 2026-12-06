code attempt 1 (my parameters):

```bash
#Lets tell R where to find all the packages then load them all up
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))

library(tidyverse)
library(tximport)
library(GenomicFeatures)
library(txdbmaker)
library(pheatmap)
library(DESeq2)
library(apeglm)
library(EnhancedVolcano)
library(ggpubr)

# check wd and set if needed
getwd()
setwd("/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/4_deseq2")

################################################################################
# load counts, metadata, and create deseq objects
################################################################################

# load combined featureCounts matrix
counts <- read.table(
  "../3_counts/counts_matrix.txt",
  header = TRUE,
  sep = "\t",
  comment.char = "#",
  check.names = FALSE,
  stringsAsFactors = FALSE
)

# featureCounts stores annotation information in first 6 columns
rownames(counts) <- counts$Geneid
count_matrix <- counts[,7:ncol(counts)]

# clean BAM names into sample names
sample_names <- gsub(
  "\\.Aligned\\.sortedByCoord\\.out\\.bam$",
  "",
  basename(colnames(count_matrix))
)

colnames(count_matrix) <- sample_names

# make counts integers
count_matrix[] <- lapply(count_matrix, as.integer)

head(count_matrix)

# build metadata from known sample assignments
samples <- data.frame(
  sample_id = c(
    "SRR13615650",
    "SRR13615651",
    "SRR13615652",
    "SRR13615653",
    "SRR13615654",
    "SRR13615655",
    "SRR13615656",
    "SRR13615657",
    "SRR13615658",
    "SRR13615659"
  ),
  condition = c(
    "Control",
    "Control",
    "Control",
    "Control",
    "Control",
    "Obese",
    "Obese",
    "Obese",
    "Obese",
    "Obese"
  )
)

samples$condition <- factor(
  samples$condition,
  levels = c("Control", "Obese")
)

# verify ordering matches count matrix
stopifnot(all(samples$sample_id == colnames(count_matrix)))

samples

################################################################################
# build the DESeq2 object
################################################################################

dds <- DESeqDataSetFromMatrix(
  countData = count_matrix,
  colData = samples,
  design = ~ condition
)

dds <- DESeq(dds)

# plot dispersion estimates
plotDispEsts(dds)

################################################################################
# summarize results
################################################################################

res <- results(dds)

head(res)
summary(res)

# order results by adjusted p-value and effect size
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]

# save all results
write.csv(
  as.data.frame(res_ord),
  file = "star_featurecounts_results.csv"
)

# see available model coefficients
resultsNames(dds)

################################################################################
# variance stabilization and PCA
################################################################################

vsd <- vst(dds)

plotPCA(vsd, intgroup = "condition")

################################################################################
# differential expression results
################################################################################

res_condition <- results(
  dds,
  alpha = 0.05,
  contrast = c("condition", "Obese", "Control")
)

# MA plot
plotMA(res_condition, ylim = c(-12, 12))

################################################################################
# significant genes
################################################################################

res_sig <- as.data.frame(
  res_condition[
    which(
      res_condition$padj < 0.05 &
        abs(res_condition$log2FoldChange) >= 1
    ),
  ]
)

# sort significant genes
res_sig <- res_sig[
  order(res_sig$padj, -abs(res_sig$log2FoldChange)),
]

# write significant results
write.csv(
  res_sig,
  file = "star_featurecounts_sig_results.csv"
)

################################################################################
# volcano plot
################################################################################

EnhancedVolcano(
  res_condition,
  x = "log2FoldChange",
  y = "padj",
  lab = rownames(res_condition),
  pCutoff = 0.05,
  FCcutoff = 1
)

################################################################################
# example normalized count plot
################################################################################

plotCounts(
  dds,
  gene = rownames(dds)[1],
  intgroup = "condition"
)

################################################################################
# heatmap of top DE genes
################################################################################

if (nrow(res_sig) >= 20) {
  
  top_genes <- rownames(res_sig)[1:20]
  
  mat <- assay(vsd)[top_genes, ]
  mat <- mat - rowMeans(mat)
  
  pheatmap(
    mat,
    cluster_rows = TRUE,
    show_rownames = TRUE,
    cluster_cols = TRUE
  )
}

################################################################################
# optional interactive MA plot
################################################################################

plotMA(res_condition, ylim = c(-12,12))

# Click points on the MA plot, then press "Finish"
idx <- identify(res$baseMean, res$log2FoldChange)

# View selected genes
rownames(res)[idx]
```

*************************************************************************************
*******************************************************************************************
********************************************************************************


Attempt 2 (paper parameters):
```bash
#Lets tell R where to find all the packages then load them all up
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))

library(tidyverse)
library(tximport)
library(GenomicFeatures)
library(txdbmaker)
library(pheatmap)
library(DESeq2)
library(apeglm)
library(EnhancedVolcano)
library(ggpubr)

# check wd and set if needed
getwd()
setwd("/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/4_deseq2")

################################################################################
# load counts, metadata, and create deseq objects
################################################################################

# load combined featureCounts matrix
counts <- read.table(
  "../3_counts/counts_matrix.txt",
  header = TRUE,
  sep = "\t",
  comment.char = "#",
  check.names = FALSE,
  stringsAsFactors = FALSE
)

# featureCounts stores annotation information in first 6 columns
rownames(counts) <- counts$Geneid
count_matrix <- counts[,7:ncol(counts)]

# clean BAM names into sample names
sample_names <- gsub(
  "\\.Aligned\\.sortedByCoord\\.out\\.bam$",
  "",
  basename(colnames(count_matrix))
)

colnames(count_matrix) <- sample_names

# make counts integers
count_matrix[] <- lapply(count_matrix, as.integer)

head(count_matrix)

# build metadata from known sample assignments
samples <- data.frame(
  sample_id = c(
    "SRR13615650",
    "SRR13615651",
    "SRR13615652",
    "SRR13615653",
    "SRR13615654",
    "SRR13615655",
    "SRR13615656",
    "SRR13615657",
    "SRR13615658",
    "SRR13615659"
  ),
  condition = c(
    "Control",
    "Control",
    "Control",
    "Control",
    "Control",
    "Obese",
    "Obese",
    "Obese",
    "Obese",
    "Obese"
  )
)

samples$condition <- factor(
  samples$condition,
  levels = c("Control", "Obese")
)

# verify ordering matches count matrix
stopifnot(all(samples$sample_id == colnames(count_matrix)))

samples

################################################################################
# build the DESeq2 object
################################################################################

dds <- DESeqDataSetFromMatrix(
  countData = count_matrix,
  colData = samples,
  design = ~ condition
)

dds <- DESeq(dds)

# plot dispersion estimates
plotDispEsts(dds)

################################################################################
# summarize results
################################################################################

res <- results(dds)

head(res)
summary(res)

# order results by adjusted p-value and effect size
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]

# save all results
write.csv(
  as.data.frame(res_ord),
  file = "star_featurecounts_results.csv"
)

# see available model coefficients
resultsNames(dds)

################################################################################
# variance stabilization and PCA
################################################################################

vsd <- vst(dds)

plotPCA(vsd, intgroup = "condition")

################################################################################
# differential expression results
################################################################################

res_condition <- results(
  dds,
  alpha = 0.10,
  contrast = c("condition", "Obese", "Control")
)

# MA plot
plotMA(res_condition, ylim = c(-12, 12))

################################################################################
# significant genes
################################################################################

res_sig <- as.data.frame(
  res_condition[
    which(
      res_condition$padj <= 0.10 &
        abs(res_condition$log2FoldChange) >= 1
    ),
  ]
)

# sort significant genes
res_sig <- res_sig[
  order(res_sig$padj, -abs(res_sig$log2FoldChange)),
]

# summarize DE genes
cat("Number of DE genes:", nrow(res_sig), "\n")

cat(
  "Upregulated genes:",
  sum(res_sig$log2FoldChange > 1),
  "\n"
)

cat(
  "Downregulated genes:",
  sum(res_sig$log2FoldChange < -1),
  "\n"
)

# write significant results
write.csv(
  res_sig,
  file = "star_featurecounts_sig_results.csv"
)

################################################################################
# volcano plot
################################################################################

EnhancedVolcano(
  res_condition,
  x = "log2FoldChange",
  y = "padj",
  lab = rownames(res_condition),
  pCutoff = 0.10,
  FCcutoff = 1,
  title = "Obese vs Control",
  subtitle = "FDR ≤ 0.10 and |log2FC| ≥ 1"
)

################################################################################
# example normalized count plot
################################################################################

plotCounts(
  dds,
  gene = rownames(dds)[1],
  intgroup = "condition"
)

################################################################################
# heatmap of top DE genes
################################################################################

if (nrow(res_sig) >= 20) {
  
  top_genes <- rownames(res_sig)[1:20]
  
  mat <- assay(vsd)[top_genes, ]
  mat <- mat - rowMeans(mat)
  
  pheatmap(
    mat,
    cluster_rows = TRUE,
    show_rownames = TRUE,
    cluster_cols = TRUE
  )
}

################################################################################
# optional interactive MA plot
################################################################################

plotMA(res_condition, ylim = c(-12,12))

# Click points on the MA plot, then press "Finish"
idx <- identify(res$baseMean, res$log2FoldChange)

# View selected genes
rownames(res)[idx]




[GO_GSEA_dotplot.pdf](https://github.com/user-attachments/files/35949191/GO_GSEA_dotplot.pdf)
[GO_GSEA_ridgeplot.pdf](https://github.com/user-attachments/files/35949192/GO_GSEA_ridgeplot.pdf)
[KEGG_GSEA_dotplot.pdf](https://github.com/user-attachments/files/35949193/KEGG_GSEA_dotplot.pdf)
