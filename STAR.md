Welcome to the EPP622-2026-Test4 wiki!

## STAR Mapping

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
--genomeFastaFiles /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/refrence_genome/GRCh38.p$
--runThreadN 8 \
--genomeSAindexNbases 14 \
--sjdbGTFfile /lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/refrence_genome/gencode.v38.p$
--sjdbOverhang 75

```
## path to output: 
/lustre/isaac24/proj/UTK0505/rkucera/module_4/rnaseq/refrence_genome
