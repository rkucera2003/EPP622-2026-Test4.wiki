Welcome to the EPP622-2026-Test4 wiki!

## Download .sra files from supplementary data source

```bash
prefetch --option-file SRR_Acc_List.txt
```
### Organize data by treatment type
```bash
mkdir ctrl
mv SRR13615650  SRR13615651  SRR13615652  SRR13615653  SRR13615654  ctrl/
mkdir Ob_F
mv SRR13615655  SRR13615656  SRR13615657  SRR13615658  SRR13615659 Ob_F/
```
### Extract .sra files out of directories
```bash
# do this for all samples
find . -type f -name "*.sra" -exec mv {} . \;
# now remove empty directories
find . -type d -empty -delete
```
### Convert .sra files to fastq
```bash
for f in *.sra; do
> 
>     echo "Processing $f"
> 
>     fasterq-dump --threads 2 "$f"
> 
> done
```
## FASTP
### first will do Ob_F group

```bash

#!/bin/bash
#SBATCH --job-name=fastp_rnaseq_Ob_F
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@utk.edu
cd /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/raw_data/Ob_F
mkdir -p Ob_F_trimmed
for R1 in *_1.fastq
do
    R2=${R1%_1.fastq}_2.fastq
    SAMPLE=${R1%_1.fastq}
    /lustre/isaac24/scratch/rkucera/miniconda3/envs/rnaseq/bin/fastp -i "$R1" -I "$R2" -o Ob_F_trimmed/${SAMPLE}$
done
```
### Now we will do ctrl group

```bash
#!/bin/bash
#SBATCH --job-name=fastp_rnaseq_Ob_F
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@utk.edu
cd /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/raw_data/ctrl
mkdir -p ctrl_trimmed
for R1 in *_1.fastq
do
    R2=${R1%_1.fastq}_2.fastq
    SAMPLE=${R1%_1.fastq}
    /lustre/isaac24/scratch/rkucera/miniconda3/envs/rnaseq/bin/fastp -i "$R1" -I "$R2" -o ctrl_trimmed/${SAMPLE}$
done
```
## Now move outputs to:
/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/0_fastp
```bash
mv /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/raw_data/ctrl/ctrl_trimmed /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/0_fastp

mv /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/raw_data/Ob_F/Ob_F_trimmed /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/0_fastp
```

## Run FASTQ for all **trimmed **files
```bash
nano fastqc.slurm
#!/bin/bash
#SBATCH --job-name=fastqc_rnaseq
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@utk.edu
module load fastqc/0.11.9
mkdir -p trimmed_fastqc_output
fastqc \
    -o trimmed_fastqc_output \
    -t 10 \
    /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/0_fastp/Ob_F_trimmed/*.fastq \
    /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/0_fastp/ctrl_trimmed/*.fastq

```
### Now run it
```bash
 sbatch trimmed_fastqc.slurm
```
FASTQC output path:/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/1_fastqc/trimmed_fastqc_output

## MultiQC
```bash
multiqc ./trimmed_fastqc_output
```
mulitqc report path: /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/1_fastqc/multiqc_report_1.html
multiqc report path for UNTRIMMED: /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/1_fastqc/multiqc_data/multiqc_report.html

## Generation of Index Files
```bash
#!/bin/bash
#SBATCH --job-name star_index
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --mem=40G
#SBATCH --time=02:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=rkucera@vols.utk.edu

module load star/2.7.6a

STAR \
--runMode genomeGenerate \
--genomeDir /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/refrence_genome \
--genomeFastaFiles /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/refrence_genome/GRCh38.primary_assembly.genome.fa \
--runThreadN 8 \
--genomeSAindexNbases 14 \
--sjdbGTFfile /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/refrence_genome/gencode.v38.primary_assembly.annotation.gtf \
--sjdbOverhang 75
```

## Map reads to reference genome

```bash
#!/bin/bash
#SBATCH --job-name=star
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@vols.utk.edu
#SBATCH --mem=64G

module load star/2.7.6a

BASE_DIR="/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq"
INDEX_DIR="${BASE_DIR}/refrence_genome"

for GROUP in ctrl Ob_F; do
  IN_DIR="${BASE_DIR}/${GROUP}_trimmed"
  OUT_DIR="${BASE_DIR}/2_mapping_star/${GROUP}"
  mkdir -p "${OUT_DIR}"
  cd "${OUT_DIR}"

  for R1 in "${IN_DIR}"/*_1*.fastq*; do
    R2=$(echo "$R1" | sed 's/_1/_2/')
    SAMPLE=$(basename "$R1" | sed -E 's/_1.*\.(fastq|fq)(\.gz)?$//')

    STAR \
      --genomeDir "${INDEX_DIR}" \
      --readFilesIn "$R1" "$R2" \
      --runThreadN 8 \
      --outFileNamePrefix "${OUT_DIR}/${SAMPLE}." \
      --outSAMtype BAM SortedByCoordinate \
      --quantMode GeneCounts \
      --outTmpDir "${OUT_DIR}/tmp_${SAMPLE}/"
  done
done
```

## Read Counts

```bash
#!/bin/bash
#SBATCH --job-name=featurecounts
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@vols.utk.edu
#SBATCH --mem=64G

module load anaconda3/2024.06

conda activate /lustre/isaac24/scratch/rkucera/miniconda3/envs/rnaseq

featureCounts \
    -p \
    -s 1 \
    -T 8 \
    -t gene \
    -g gene_id \
    -F GTF \
    -a gencode.v38.primary_assembly.annotation.gtf \
    -o counts_matrix.txt \
    *.Aligned.sortedByCoord.out.bam
```

## SAMTOOLS Stats

```bash
#!/bin/bash
#SBATCH --job-name=featurecounts
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@vols.utk.edu
#SBATCH --mem=64G

module load samtools

for bam in *.Aligned.sortedByCoord.out.bam
do
    samtools stats "$bam" > "${bam%.bam}.stats"
done
```
## combine with mulitqc
```bash
multiqc .
```
results path: /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/3_counts/stats/multiqc_report.html

## DESeq2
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
library(pheatmap)

# check wd and set if needed
getwd()
setwd("/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/4_deseq2")

################################################################################
# load counts, metadata, and create deseq objects
################################################################################


# load combined featureCounts matrix
counts <- read.table(
  "../3_featureCounts/counts_matrix.txt",
  header = TRUE,
  sep = "\t",
  comment.char = "#",
  check.names = FALSE,
  stringsAsFactors = FALSE
)

# featureCounts stores metadata in first 6 columns
rownames(counts) <- counts$Geneid
count_matrix <- counts[,7:ncol(counts)]
# clean BAM names into sample names
sample_names <- gsub("\\.Aligned\\.sortedByCoord\\.out\\.bam$", "",
                     basename(colnames(count_matrix)))

colnames(count_matrix) <- sample_names

# make counts integers
count_matrix[] <- lapply(count_matrix, as.integer)

head(count_matrix)

# build metadata from your actual samples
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

samples$condition <- factor(samples$condition,
                            levels = c("Control","Obese"))

# make sure sample order matches count matrix
stopifnot(all(samples$sample_id == colnames(count_matrix)))

samples

# convert fields to factors; set "0h" as the reference level
samples$time      <- factor(samples$time, levels = c("0h", "3h"))
samples$replicate <- factor(samples$replicate)

# sanity check: sample order in metadata must match count matrix columns
stopifnot(all(samples$sample_id == colnames(count_matrix)))
samples

# convert fields to factors; set "0h" as the reference level
samples$time      <- factor(samples$time, levels = c("0h", "3h"))
samples$replicate <- factor(samples$replicate)

# sanity check: sample order in metadata must match count matrix columns
stopifnot(all(samples$sample_id == colnames(count_matrix)))
samples

################################################################################
# build the DESeq2 object
################################################################################
dds <- DESeqDataSetFromMatrix(
  countData = count_matrix,
  colData   = samples,
  design    = ~ condition
)

dds <- DESeq(dds)
# plot dispersion
plotDispEsts(dds)
# https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#dispersion-plot-and-fitting-alternatives

################################################################################
# summarize results
################################################################################
# our simple model lets us make a very simple results object
res <- results(dds)

head(res)
summary(res)

# order the results by smallest padj, then largest absolute log change
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]

# save the file
write.csv(res_ord, file="star_featurecounts_results.csv")

# get a list of the groupings (to use in contrasts if > 2 groups are in your design)
resultsNames(dds)

# perform variance stabilization transformation (move data to a scale less influenced by highly expressed genes)
vsd <- vst(dds)

# plot a PCA using the vst object, color groups by time (0 vs. 3 hours)
plotPCA(vsd, intgroup = c("condition"))

# create a contrast with alpha cutoff (first list item is condition from samples object)
res_time <- results(dds, alpha = 0.05, contrast = c("time", "3h", "0h"))

# make a MA plot of differential expression
plotMA(res_condition, ylim=c(-12,12))

# now create a contrast in the opposite direction
res_condition <- results(dds, alpha = 0.05, contrast = c("condition", "control", "obese"))

# does the MA plot look identical?
plotMA(res_time, ylim=c(-12,12))

# manually filter the file down to desired padj level...
res_sig <- as.data.frame(res[ which(res$padj < 0.05),])

# ...and sort based on log2fold values ()
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]

# write the significant results to file
write.csv(res_sig, file="star_featurecounts_sig_results.csv")

# make a detailed volcano plot
EnhancedVolcano(res, x = 'log2FoldChange',
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = 'padj',)

# Lots of possible adjustments, see https://bioconductor.org/packages/3.23/bioc/vignettes/EnhancedVolcano/inst/doc/EnhancedVolcano.html#modify-cut-offs-for-log2fc-and-p-value-specify-title-adjust-point-and-label-size

# create a plot for a single gene using the normalized counts
plotCounts(dds, gene="gene-AT4G25480", intgroup="time")

# these can get far more complex, e.g. https://www.ncbi.nlm.nih.gov/core/lw/2.0/html/tileshop_pmc/tileshop_pmc_inline.html?title=Click%20on%20image%20to%20zoom&p=PMC3&id=7059448_fpls-11-00180-g001.jpg

# create a heatmap using the vst object from above (top 20 genes based on log2foldChange)
top_genes <- rownames(res_sig)[head(order(res_sig$padj, -abs(res_sig$log2FoldChange)), 20)]
mat <- assay(vsd)[top_genes, ]
mat <- mat - rowMeans(mat)
mat <- data.frame(mat)

pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)

##-------------------
## interactive plot
## This crashed my R session on isaac, so leaving for the end in case it crashes again
## Save any code or results before running!
##-------------------
plotMA(res_time, ylim=c(-12,12))

# run this, then click on a point on the plot, be sure to hit "Finish" in the upper right of the plot
idx <- identify(res$baseMean, res$log2FoldChange)

# now see the gene name of that point
rownames(res)[idx]

```







| Length | Del (Chr9) | Del (Whole) | Dup (Chr9) | Dup (Whole) | Inv (Chr9) | Inv (Whole) | Ins (Chr9) | Ins (Whole) | TRA (Chr9) | TRA (Whole) | UNK (Chr9) | UNK (Whole |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50 bp | 3892 |14986 | 0 | 0 | 3 | 0 | 3836 | 12933 | 0 | 2828 | 0 | 0 |
| 50-100 bp | 0 | 0 | 3110 | 9232 | 0 | 0 | 4 | 0 | 3030 | 8181 | 0 | 0 |
| 100-1000 bp | 0 | 0 | 5529 | 9570 | 104 | 8 | 57 | 103 | 4115 | 8405 | 0 | 0 |
| 1000-10000 bp | 0 | 0 | 2411 | 5589 | 338 | 79 | 73 | 97 | 2712 | 3731 | 0 | 0 |
| 10000+ bp | 0 | 0 | 666 | 1779 | 87 | 87 | 67 | 134 | 61 | 144 | 0 | 0 |

