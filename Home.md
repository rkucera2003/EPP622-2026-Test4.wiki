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
output path for ctrl group: rkucera@login2:/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/2_mapping_star/ctrl

output path for Ob_F group: rkucera@login2:/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/2_mapping_star/Ob_F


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
Counts path: /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/3_counts/counts_matrix.txt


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
See DeSeq2 module 4 page!

| Length | Del (Chr9) | Del (Whole) | Dup (Chr9) | Dup (Whole) | Inv (Chr9) | Inv (Whole) | Ins (Chr9) | Ins (Whole) | TRA (Chr9) | TRA (Whole) | UNK (Chr9) | UNK (Whole |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50 bp | 3892 |14986 | 0 | 0 | 3 | 0 | 3836 | 12933 | 0 | 2828 | 0 | 0 |
| 50-100 bp | 0 | 0 | 3110 | 9232 | 0 | 0 | 4 | 0 | 3030 | 8181 | 0 | 0 |
| 100-1000 bp | 0 | 0 | 5529 | 9570 | 104 | 8 | 57 | 103 | 4115 | 8405 | 0 | 0 |
| 1000-10000 bp | 0 | 0 | 2411 | 5589 | 338 | 79 | 73 | 97 | 2712 | 3731 | 0 | 0 |
| 10000+ bp | 0 | 0 | 666 | 1779 | 87 | 87 | 67 | 134 | 61 | 144 | 0 | 0 |

