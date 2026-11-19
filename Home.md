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
Run FASTQ for all files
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
module load FastQC
mkdir -p fastqc_output
fastqc \
    -o fastqc_output \
    -t 10 \
    /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/raw_data/Ob_F/*.fastq \
    /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/raw_data/ctrl/*.fastq
```
### Now run it
```bash
 sbatch fastqc.slurm
```

## Call structural variants on that BAM with cuteSV.
```bash
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@utk.edu
# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/rkucera/test3/01_minimap/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done
```

## Stats with SURVIVOR
```
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```
path to vcf stats results: `/lustre/isaac24/proj/UTK0505/rkucera/test3/02_cutesv/CherBrave3.vcf.stats.txt`

path to bam file stats: `/lustre/isaac24/proj/UTK0505/rkucera/test3/01_minimap/CherBrave3.stats.txt`

## Chromosome 9 results from lab vs. Whole-genome

| Length | Del (Chr9) | Del (Whole) | Dup (Chr9) | Dup (Whole) | Inv (Chr9) | Inv (Whole) | Ins (Chr9) | Ins (Whole) | TRA (Chr9) | TRA (Whole) | UNK (Chr9) | UNK (Whole |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50 bp | 3892 |14986 | 0 | 0 | 3 | 0 | 3836 | 12933 | 0 | 2828 | 0 | 0 |
| 50-100 bp | 0 | 0 | 3110 | 9232 | 0 | 0 | 4 | 0 | 3030 | 8181 | 0 | 0 |
| 100-1000 bp | 0 | 0 | 5529 | 9570 | 104 | 8 | 57 | 103 | 4115 | 8405 | 0 | 0 |
| 1000-10000 bp | 0 | 0 | 2411 | 5589 | 338 | 79 | 73 | 97 | 2712 | 3731 | 0 | 0 |
| 10000+ bp | 0 | 0 | 666 | 1779 | 87 | 87 | 67 | 134 | 61 | 144 | 0 | 0 |

