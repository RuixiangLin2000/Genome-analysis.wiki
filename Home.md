Welcome to the Genome-analysis wiki!
# Genome Analysis Project - Niphotrichum japonicum

# Overview of the project
This project re-analyzes the data from Zhou et al. (2023): 
*Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses* (Frontiers in Plant Science). 
The goal is to reproduce the main genomic and transcriptomic analyses using the original sequencing data.

## Goals
- Assemble and annotate a portion (chromosome 3) of the *N. japonicum* genome
- Evaluate the quality of the assembly
- Identify differentially expressed genes (DEGs) between control and heat stress conditions (42°C, 12h)
- Understand the bioinformatics workflow for genome assembly, annotation and expression analysis

## Type of sample
- Gametophyte tissue of *Niphotrichum japonicum* (moss), collected from Qianshan, Anqing, Anhui Province, China
- Heat stress experiment: plants cultured at 42°C for 12h vs control at 20°C

## Type of data
| Data type                         | Files                                    | Usage                   |
|-----------------------------------|------------------------------------------|-------------------------|
| Nanopore long reads               | `chr3_clean_nanopore.fq.gz`              | Genome assembly         |
| Illumina short reads (paired-end) | `chr3_illumina_R1/R2.fastq.gz`           | Polishing assembly      |
| Hi-C reads (paired-end)           | `chr3_hiC_R1/R2.fastq.gz`                | Scaffolding (extra)     |
| Illumina whole genome             | `CRR809859_f1/r2.fq.gz`                  | Polishing support       |
| RNA-seq (paired-end)              | `Control_1-3`, `Heat_treated_42_12h_1-3` | Differential expression |

# Which analyses / softwares
## Basic analyses (required)
| Step | Software | Input | Output |
|------|----------|-------|--------|
| Quality control | FastQC | Raw reads (.fq.gz) | QC report |
| Reads trimming | Trimmomatic | Raw reads | Trimmed reads |
| Quality control (post-trim) | FastQC | Trimmed reads | QC report |
| Genome assembly | Flye | Nanopore reads | Contigs (.fasta) |
| Assembly polishing | Pilon | Contigs + Illumina reads | Polished assembly |
| Assembly evaluation | QUAST + BUSCO | Polished assembly | Quality metrics |
| Repeat masking | RepeatMasker | Polished assembly | Masked assembly |
| Structural annotation | BRAKER3 | Masked assembly + RNA-seq | Gene models (.gff) |
| Functional annotation | eggNOGmapper | Predicted proteins | Functional annotation |
| RNA mapping | HISAT2 | Trimmed RNA-seq reads | BAM files |
| Read counting | HTSeq / featureCounts | BAM + GFF | Count table |
| Differential expression | DESeq2 (R) | Count table | DEGs list |

## Quality Control

### Tool
FastQC(version 0.12.1)

### Rationale
Quality control was performed on all Illumina reads (genomic and 
transcriptomic) before trimming and downstream analyses, to assess 
read quality, adapter contamination, and other potential issues.

### Input files
- Genomic Illumina reads: `chr3_illumina_R1.fastq.gz`, `chr3_illumina_R2.fastq.gz`
- Transcriptomic RNA-seq reads: `Control_1-3` and `Heat_treated_42_12h_1-3` (f1/r2)

### Command
```bash
fastqc \
  /home/ruixi/Genome-analysis/raw_data/genomics_chr3/chr3_illumina_R1.fastq.gz \
  /home/ruixi/Genome-analysis/raw_data/genomics_chr3/chr3_illumina_R2.fastq.gz \
  /home/ruixi/Genome-analysis/raw_data/transcriptomic/*.fq.gz \
  -o /home/ruixi/Genome-analysis/analyses/01_QC/
```

### Results - chr3_illumina_R1
| Measure | Value |
|---------|-------|
| Total Sequences | 20,979,851 |
| Total Bases | 3.1 Gbp |
| Sequence length | 30-150 bp |
| %GC | 41% |
| Poor quality sequences | 0 |

**Summary:**
| Module | Status |
|--------|--------|
| Basic Statistics | ✅ Pass |
| Per base sequence quality | ✅ Pass |
| Per tile sequence quality | ✅ Pass |
| Per sequence quality scores | ✅ Pass |
| Per base sequence content | ⚠️ Warning |
| Per sequence GC content | ✅ Pass |
| Per base N content | ✅ Pass |
| Sequence Length Distribution | ⚠️ Warning |
| Sequence Duplication Levels | ⚠️ Warning |
| Overrepresented sequences | ✅ Pass |
| Adapter Content | ✅ Pass |

### Interpretation
Overall data quality is high. Warnings observed in:
- **Per base sequence content**: The first ~9 bases show slight
fluctuation in A/T/C/G proportions, which then stabilize for the rest 
of the read. 
- **Sequence Length Distribution**: The vast majority of reads 
(~18 million) are 150 bp, with only a very small fraction being shorter 
(30-150 bp range).
- **Sequence Duplication Levels**: ~47% of sequences appear 
only once, with 66.96% of sequences remaining if deduplicated.

No adapter contamination detected. GC content (41%) is consistent with 
the reported genome GC content in the original paper (41.86%).

## Reads trimming

### Tool
Trimmomatic/0.39-Java-17

### Command
```bash
trimmomatic PE \
  /home/ruixi/Genome-analysis/raw_data/genomics_chr3/chr3_illumina_R1.fastq.gz \
  /home/ruixi/Genome-analysis/raw_data/genomics_chr3/chr3_illumina_R2.fastq.gz \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R1_trimmed.fastq.gz \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R1_unpaired.fastq.gz \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R2_trimmed.fastq.gz \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R2_unpaired.fastq.gz \
  ILLUMINACLIP:$EBROOTTRIMMOMATIC/adapters/TruSeq3-PE.fa:2:30:10 \
  LEADING:3 \
  TRAILING:3 \
  SLIDINGWINDOW:4:15 \
  MINLEN:36 \
  -threads 2
```
### Parameters
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `ILLUMINACLIP` | `TruSeq3-PE.fa:2:30:10` | Standard value from Trimmomatic documentation |
| `LEADING` | 3 | Standard value from Trimmomatic documentation |
| `TRAILING` | 3 | Standard value from Trimmomatic documentation |
| `SLIDINGWINDOW` | 4:15 | Standard value from Trimmomatic documentation |
| `MINLEN` | 36 | Standard value from Trimmomatic documentation |
| `-threads` | 2 | Maximum allowed cores on UPPMAX for this course |

## Quality control (post-trim)

### Tool
FastQC(version 0.12.1)

### command
```
bash
fastqc \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R1_trimmed.fastq.gz \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R2_trimmed.fastq.gz \
  -o /home/ruixi/Genome-analysis/analyses/01_QC/
```

### Results Comparison
| Measure | Pre-trimming | Post-trimming |
|---------|-------------|---------------|
| Total Sequences | 20,979,851(100%) | 20,736,932(98.84%) both surviving; 6,777 (0.03%) dropped |
| Sequence length Distribution| 30-150 bp range, majority at 150 bp | 36-150 bp range, majority at 150 bp |
| %GC | 41% | 41% |
| Sequence Duplication Levels | ⚠️ Warning (66.96% remaining if deduplicated) | ⚠️ Warning (67% remaining if deduplicated) |
| Per base sequence quality | ✅ Pass (Q35-36 throughout) | ✅ Pass (Q35-36 throughout) |
| Adapter Content | ✅ Pass (no contamination) | ✅ Pass (no contamination) |
| Poor quality sequences | 0 | 0 |

**Changes after trimming:**
- Sequence Duplication Levels remains as warning (67% remaining if 
  deduplicated), consistent with pre-trimming result. 
- Minimum read length increased from 30 bp to 36 bp, consistent 
  with MINLEN:36 parameter
- Per base sequence quality remained high throughout.
- Overall 98.84% of read pairs were retained, with only 0.03% dropped

Results for R2 are consistent with R1, showing the same warnings 
and similar quality metrics.

The minimal changes observed after trimming are expected, as the raw 
data filename (`chr3_clean_nanopore.fq.gz`, `chr3_illumina_R1.fastq.gz`) 
suggests the data may have undergone preprocessing, which is consistent with the student manual noting that 
"trimmed reads are provided for some projects". This is further supported 
by the absence of adapter contamination and high base quality scores 
observed in the pre-trimming FastQC report.




## Genome Assembly

### Tool
Flye v2.9.6

### Rationale
Flye was chosen for de novo assembly of Nanopore long reads, as it is
specifically designed for long-read sequencing data and can handle large
eukaryotic genomes efficiently.

### Input
- Nanopore long reads: `chr3_clean_nanopore.fq.gz`
  - Total read length: 10,024,814,876 bp
  - Reads N50/N90: 27,021 / 7,196 bp
  - Minimum overlap set to: 7,000 bp

### Command
```bash
flye \
  --nano-raw /home/ruixi/Genome-analysis/raw_data/genomics_chr3/chr3_clean_nanopore.fq.gz \
  --out-dir /home/ruixi/Genome-analysis/analyses/02_assembly/flye_chr3_v2 \
  --genome-size 16m \
  --threads 2
```

### Parameters
| Parameter | Value | Description |
|-----------|-------|-------------|
| `--nano-raw` | `chr3_clean_nanopore.fq.gz` | Input Nanopore reads (raw, not corrected) |
| `--out-dir` | `flye_chr3_v2/` | Output directory for assembly results |
| `--genome-size` | `16m` | Expected genome size, based on complete genome size (191 Mb) divided by 14 chromosomes |
| `--threads` | 2 | Number of CPU threads (maximum allowed on UPPMAX) |

### Results
| Metric | Value |
|--------|-------|
| Total length | 12,410,309 bp (12.4 Mb) |
| Number of contigs | 16 |
| Largest contig | 5,054,216 bp (5.1 Mb) |
| N50 | 2,402,726 bp (2.4 Mb) |
| N90 | 854,722 bp |
| L50 | 2 |
| Mean coverage | 598x 

draft_assembly
| Metric | Value |
|--------|-------|
| Number of contigs | 53 |
| Total length | 21,625,479 bp (21.6 Mb) |
| Minimum contig length | 42,477 bp |
| Average contig length | 408,028 bp |
| Largest contig | 8,295,361 bp (8.3 Mb) |
| N50 | 3,893,724 bp (3.9 Mb) |



### Interpretation
The assembly resulted in 16 contigs with a total length of 12.4 Mb and 
an N50 of 2.4 Mb. The L50 of 2 indicates that only 2 contigs are needed 
to cover 50% of the assembly, suggesting good assembly continuity. The 
`--genome-size 16m` parameter was essential to prevent Flye from 
overcollapsing the assembly during the internal polishing stage. Without 
this parameter, Flye filtered out most contigs and produced only 1 contig 
of 1.78 Mb (see Troubleshooting section below).

### Troubleshooting
The first assembly run without `--genome-size` resulted in only 1 contig 
of 1.78 Mb due to overcollapse during Flye's internal polishing stage. 
This was identified by examining the draft assembly using SeqKit:

```bash
seqkit stats -N 50 /home/ruixi/Genome-analysis/analyses/02_assembly/flye_chr3/00-assembly/draft_assembly.fasta
```

| Metric | Draft assembly | Final assembly (no --genome-size) |
|--------|---------------|----------------------------------|
| Number of contigs | 53 | 1 |
| Total length | 21.6 Mb | 1.78 Mb |
| N50 | 3.9 Mb | 1.78 Mb |

Flye initially generated 87 contigs during the contigger stage, but the final assembly contains only 1 fragment (1,782,011 bp). 86 contigs were filtered out, possibly due to low quality or being identified as redundant sequences.

The final assembly size of 1.78 Mb is smaller than expected for chromosome 3. Based on the complete genome size of 191 Mb across 14 chromosomes, chromosome 3 would be expected to be approximately 14 Mb. Using the total read length (10,024,814,876 bp) divided by the mean coverage (598x) gives an estimated genome size of ~16.7 Mb, further suggesting that the assembly may be incomplete.

Only 92.7% of reads aligned to the repeat graph (8,392,594,826 / 9,049,125,522), meaning approximately 7.3% of sequencing data was not incorporated into the final assembly.

After discussion with the course instructor, the assembly was re-run 
with `--genome-size 16m`, resulting in a more complete assembly of 
16 contigs and 12.4 Mb. The small assembly size (1.78 Mb) was caused by not specifying the 
`--genome-size` flag in Flye. Without this parameter, Flye 
automatically estimated the genome size and filtered out contigs 
it considered less important, resulting in only 1 contig. 

## Assembly Polishing

### Tools
BWA v0.7.19 and Pilon v1.24

### Rationale
Nanopore sequencing has a higher error rate compared to Illumina 
sequencing, particularly in homopolymer regions. Pilon was used to 
correct remaining errors in the Flye assembly using high-accuracy 
Illumina short reads. BWA was first used to map the trimmed Illumina 
reads to the assembly, generating a BAM file required by Pilon.

### Commands

```bash
# Step 1: Index the assembly and map Illumina reads with BWA
bwa index /home/ruixi/Genome-analysis/analyses/02_assembly/flye_chr3_v2/assembly.fasta

bwa mem -t 2 \
  /home/ruixi/Genome-analysis/analyses/02_assembly/flye_chr3_v2/assembly.fasta \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R1_trimmed.fastq.gz \
  /home/ruixi/Genome-analysis/analyses/01_QC/trimmed/chr3_illumina_R2_trimmed.fastq.gz \
  | samtools sort -@ 2 -o /home/ruixi/Genome-analysis/analyses/03_polishing_v2/illumina_mapped.bam

samtools index /home/ruixi/Genome-analysis/analyses/03_polishing_v2/illumina_mapped.bam

# Step 2: Polish assembly with Pilon
java -Xmx96G -jar $EBROOTPILON/pilon.jar \
  --genome /home/ruixi/Genome-analysis/analyses/02_assembly/flye_chr3_v2/assembly.fasta \
  --frags /home/ruixi/Genome-analysis/analyses/03_polishing_v2/illumina_mapped.bam \
  --output pilon_polished \
  --outdir /home/ruixi/Genome-analysis/analyses/03_polishing_v2/pilon_output \
  --threads 2
```

### Parameters
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `bwa mem -t` | 2 | Number of threads |
| `samtools sort -@` | 2 | Number of threads for sorting |
| `java -Xmx96G` | 96G | Maximum memory allocated to Pilon |
| `--frags` | `illumina_mapped.bam` | Paired-end Illumina reads mapped to assembly |
| `--threads` | 2 | Maximum allowed cores on UPPMAX |

### Results
| Metric | Pre-polish | Post-polish |
|--------|------------|-------------|
| Total length | 12,410,309 bp | 12,434,559 bp |
| # contigs | 16 | 16 |
| N50 | 2,402,726 bp | 2,407,163 bp |
| GC (%) | 41.79% | 41.65% |
| N's per 100 kbp | 0.00 | 0.00 |

### Interpretation
Pilon increased the total assembly length by 24,250 bp, correcting 
sequencing errors introduced by Nanopore sequencing. The number of 
contigs remained the same (16), and N50 slightly improved. The minimal changes observed are expected, as the 
Flye assembly was already of high quality.

## Assembly Evaluation

### Tools
QUAST v5.3.0 and BUSCO v5.8.2

### Rationale
Assembly quality was evaluated using two complementary tools:
- **QUAST** assesses structural assembly statistics (contig number, 
  length, N50, GC content)
- **BUSCO** assesses gene space completeness by searching for 
  conserved single-copy orthologs

Both tools were run on the polished assembly (pilon_polished.fasta) 
and QUAST was also run on the pre-polish assembly for comparison.

### Commands
```bash
# QUAST - comparing pre and post polish assemblies
quast.py \
  /home/ruixi/Genome-analysis/analyses/02_assembly/flye_chr3_v2/assembly.fasta \
  /home/ruixi/Genome-analysis/analyses/03_polishing_v2/pilon_output/pilon_polished.fasta \
  -o /home/ruixi/Genome-analysis/analyses/04_evaluation/quast_output_v2

# BUSCO - evaluating gene space completeness
busco \
  -i /home/ruixi/Genome-analysis/analyses/03_polishing_v2/pilon_output/pilon_polished.fasta \
  -o busco_output_v2 \
  --out_path /home/ruixi/Genome-analysis/analyses/04_evaluation/ \
  -l viridiplantae_odb10 \
  -m genome \
  -c 2
```

### QUAST Results

| Metric | Pre-polish (Flye v2) | Post-polish (Pilon) |
|--------|---------------------|---------------------|
| # contigs | 16 | 16 |
| Total length | 12,410,309 bp (12.4 Mb) | 12,434,559 bp (12.4 Mb) |
| Largest contig | 5,054,216 bp | 5,065,457 bp |
| GC (%) | 41.79% | 41.65% |
| N50 | 2,402,726 bp | 2,407,163 bp |
| N90 | 854,722 bp | 857,423 bp |
| L50 | 2 | 2 |
| N's per 100 kbp | 0.00 | 0.00 |

**Interpretation:**
Pilon polishing increased the total assembly length by 24,250 bp, 
correcting sequencing errors introduced by Nanopore sequencing. GC 
content decreased slightly from 41.79% to 41.65%. No 
unknown bases (N's) were present in either assembly, indicating high 
assembly quality. The L50 of 2 indicates that only 2 contigs are 
needed to cover 50% of the total assembly length.

### BUSCO Results

| Metric | Value |
|--------|-------|
| Complete (C) | 8.7% (37/425) |
| Single-copy (S) | 7.3% (31/425) |
| Duplicated (D) | 1.4% (6/425) |
| Fragmented (F) | 0.5% (2/425) |
| Missing (M) | 90.8% (386/425) |
| Database | viridiplantae_odb10 |
| Total BUSCO groups | 425 |

**Interpretation:**
The BUSCO completeness score of 8.7% is expected, given that we only 
assembled chromosome 3, which represents approximately 6.5% of the 
complete genome (12.4 Mb / 191 Mb). The viridiplantae_odb10 database 
contains 425 conserved genes distributed across the entire genome, so 
only a small fraction is expected on chromosome 3. The original paper 
reported a BUSCO score of ~97% for the complete genome assembly. 
Compared to the first assembly (1.6%, 7/425), the new assembly shows 
a significant improvement (8.7%, 37/425), confirming that the 
`--genome-size` parameter was essential for obtaining a more complete 
assembly. No fragmented BUSCOs were found, suggesting that the genes 
present are fully assembled.



## Repeat Masking

### Tools
RepeatModeler v2.0.7 and RepeatMasker v4.2.1

### Rationale
Repeat masking is required before structural annotation with BRAKER3, 
as unmasked repeats can be incorrectly predicted as genes. RepeatModeler 
was first used to build a de novo repeat library specific to the 
N. japonicum chromosome 3 assembly. RepeatMasker then used this 
custom library to softmask the assembly (converting repeat regions 
to lowercase letters), which is required by BRAKER3.

### Commands

```bash
# Step 1: Build database and run RepeatModeler
cd /home/ruixi/Genome-analysis/analyses/05_masking_v2

BuildDatabase \
  -name chr3_db_v2 \
  /home/ruixi/Genome-analysis/analyses/03_polishing_v2/pilon_output/pilon_polished.fasta

RepeatModeler \
  -database chr3_db_v2 \
  -threads 2

# Step 2: Run RepeatMasker with custom library
RepeatMasker \
  -pa 2 \
  -lib /home/ruixi/Genome-analysis/analyses/05_masking_v2/chr3_db_v2-families.fa \
  -dir /home/ruixi/Genome-analysis/analyses/05_masking_v2 \
  -xsmall \
  /home/ruixi/Genome-analysis/analyses/03_polishing_v2/pilon_output/pilon_polished.fasta
```

### Parameters
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `-threads` | 2 | Number of threads for RepeatModeler |
| `-pa` | 2 | Number of parallel jobs for RepeatMasker |
| `-lib` | `chr3_db_v2-families.fa` | Custom repeat library from RepeatModeler |
| `-xsmall` | - | Softmasking: converts repeats to lowercase, required by BRAKER3 |

### Results

**RepeatModeler:**
- 105 repeat families identified

**RepeatMasker:**
| Metric | Value |
|--------|-------|
| Total length | 12,434,559 bp |
| Bases masked | 1,999,966 bp (16.08%) |
| LTR elements (Gypsy/DIRS1) | 203 elements (2.52%) |
| LTR elements (Ty1/Copia) | 48 elements (0.54%) |
| DNA transposons | 61 elements (0.41%) |
| Unclassified repeats | 4,080 elements (11.65%) |
| Simple repeats | 2,474 elements (0.97%) |

### Interpretation
16.08% of the chromosome 3 assembly was softmasked. The dominant repeat types are Gypsy/DIRS1 LTR retrotransposons (2.52%) and Ty1/Copia LTR retrotransposons (0.54%), which is lower than the original paper's reported repeat content of 32.34% for the complete genome. However, the repeat type composition is consistent, with LTR elements being the dominant component in both cases. DNA transposons were also detected (0.41%), which were absent in the first assembly analysis.

The masking percentage (16.08%) is lower than the reported 34.74% 
for the complete genome. This may be because the custom repeat library was 
built from chromosome 3 alone rather than the complete genome. The high proportion of 
unclassified repeats (11.65%) also suggests that many repeat elements 
could not be classified with the available library.

## Structural Annotation

### Tool
BRAKER3 v3.0.8

### Rationale
BRAKER3 combines GeneMark-ETP and AUGUSTUS to predict gene structures 
using both RNA-seq and protein evidence. It was run in ETP (Evidence 
from Transcripts and Proteins) mode, which uses three types of evidence:
1. Masked genome sequence
2. RNA-seq BAM files (from HISAT2 mapping)
3. Protein sequences from related species (*Ceratodon purpureus*)

### Setup
AUGUSTUS config directory was copied from the singularity container:
```bash
singularity exec \
  -B /home/ruixi:/home/ruixi \
  /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/braker3.sif \
  cp -r /opt/Augustus/config/. /home/ruixi/bin/augustus_config/
```

### Command
```bash
singularity exec \
  -B "$Home":"$Home" \
  -B "$AUGUSTUS_CONFIG_PATH":/augustus_config \
  -B "$TMPDIR":/tmp \
  /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/braker3.sif \
  braker.pl \
    --genome=/home/ruixi/Genome-analysis/analyses/05_masking_v2/pilon_polished_min10000.fasta.masked \
    --softmasking \
    --bam=Control_1.bam,Control_2.bam,Control_3.bam,Heat_treated_42_12h_1.bam,Heat_treated_42_12h_2.bam,Heat_treated_42_12h_3.bam \
    --species=Niphotrichum_japonicum_2 \
    --prot_seq=/home/ruixi/Genome-analysis/C_purpureus.faa \
    --threads=8 \
    --workingdir=/home/ruixi/Genome-analysis/analyses/06_annotation_v2 \
    --AUGUSTUS_CONFIG_PATH=/augustus_config
```

### Parameters
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `--genome` | `pilon_polished_min10000.fasta.masked` | Softmasked assembly filtered for contigs >=10000 bp |
| `--softmasking` | - | Tells BRAKER3 that genome is softmasked |
| `--bam` | 6 BAM files | RNA-seq evidence from all 6 samples |
| `--prot_seq` | `C_purpureus.faa` | Protein evidence from related moss species |
| `--species` | `Niphotrichum_japonicum_2` | New species name for AUGUSTUS training |
| `--threads` | 8 | Required for optimize_augustus.pl step |

### Troubleshooting
BRAKER3 repeatedly failed at the optimize_augustus.pl step with the 
error "Could not read accuracy values from predictions.txt". This was 
because BRAKER3 internally uses --cpus=8 for optimization, which 
exceeded our initial 2-core allocation. The issue was resolved by 
using 8 cores as recommended by the course instructor.

Contigs shorter than 10,000 bp were filtered out before running 
BRAKER3, as short contigs can cause issues during AUGUSTUS training.

### Results
| Metric | Value |
|--------|-------|
| Transcripts predicted | 35,523 |
| Genes predicted | 35,140 |
| Proteins predicted | 1,894 |
| Initial training accuracy | 0.726 |

### Interpretation
The original paper reported 26,898 protein-coding genes for the complete 
genome, so chromosome 3 would be expected to contain approximately 
1,700-2,000 genes. BRAKER3 predicted 1,894 proteins on chromosome 3. 
This is consistent with the expected number of genes on chromosome 3, which represents 
approximately 6.5% of the complete genome (12.4 Mb / 191 Mb). 
The high number of gene/transcript records in the 
GTF file (35,140/35,523) reflects multiple features per gene 
(exons, CDS, etc.) rather than unique genes.

### Gene density analysis

To evaluate the annotation quality, gene density was calculated and 
compared to the original paper:

```bash
# Count number of genes in GTF file
grep -P "\tgene\t" /home/ruixi/Genome-analysis/analyses/06_annotation_v2/braker.gtf | wc -l
```

| Metric | Our result | Paper (complete genome) |
|--------|-----------|------------------------|
| Number of genes | 1,511 | 26,898 |
| Genome size | 12.4 Mb | 191.61 Mb |
| Gene density | 12.19 genes/100 kb | 14.39 genes/100 kb |

Our gene density (12.19 genes/100 kb) is slightly lower than the 
reported value in the original paper (14.39 genes/100 kb), but is 
within a reasonable range. The difference may be due to:
- BRAKER3 training was based on chromosome 3 data only, which may 
  result in a less optimized gene model compared to training on the 
  complete genome
- Contigs shorter than 10,000 bp were filtered out before annotation, 
  which may have removed some gene-containing regions

Note: the number of predicted proteins (1,894) is slightly higher than 
the number of annotated genes (1,511), as some genes may have multiple 
transcripts, but are counted as a single gene in the GTF file.

## Functional Annotation

### Tool
eggNOGmapper v2.1.13

### Rationale
eggNOGmapper was used to assign functional annotations to the predicted 
proteins from BRAKER3. It uses precomputed eggNOG orthology assignments 
to provide GO terms, KEGG pathways, and functional descriptions for 
each predicted protein.

### Input
- Predicted proteins from BRAKER3: `braker.aa` (1,894 proteins)

### Command
```bash
emapper.py \
  -i /home/ruixi/Genome-analysis/analyses/06_annotation_v2/braker.aa \
  --output braker_eggnog \
  --output_dir /home/ruixi/Genome-analysis/analyses/07_functional_annotation \
  --data_dir /home/ruixi/Genome-analysis/resources/eggnog-mapper/rackham \
  -m diamond \
  --cpu 2
```

### Parameters
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `-i` | `braker.aa` | Input protein sequences from BRAKER3 |
| `-m` | `diamond` | Search method (faster than hmmer) |
| `--data_dir` | `rackham/` | eggNOG database location on UPPMAX |
| `--cpu` | 2 | Maximum allowed cores on UPPMAX |

### Results
| Metric | Value |
|--------|-------|
| Input proteins | 1,894 |
| Successfully annotated | 1,393 |
| Annotation rate | 73.5% |

### Output files
- `braker_eggnog.emapper.annotations` — functional annotations including GO terms, KEGG pathways
- `braker_eggnog.emapper.hits` — homology search hits
- `braker_eggnog.emapper.seed_orthologs` — seed ortholog assignments


### Interpretation
73.5% of predicted proteins (1,393/1,894) received functional annotations, indicating that most predicted genes on chromosome 3 have homologs in related organisms. This suggests that the majority of predicted genes are likely real rather than annotation artefacts.

## RNA-seq Trimming

### Tool
Trimmomatic v0.39

### Rationale
Quality trimming was performed on all RNA-seq samples before mapping 
to remove low quality bases and ensure accurate alignment to the 
reference genome.

### Command
```bash
trimmomatic PE \
  <sample>_f1.fq.gz \
  <sample>_r2.fq.gz \
  <sample>_f1_trimmed.fq.gz \
  <sample>_f1_unpaired.fq.gz \
  <sample>_r2_trimmed.fq.gz \
  <sample>_r2_unpaired.fq.gz \
  ILLUMINACLIP:$EBROOTTRIMMOMATIC/adapters/TruSeq3-PE.fa:2:30:10 \
  LEADING:3 \
  TRAILING:3 \
  SLIDINGWINDOW:4:15 \
  MINLEN:36 \
  -threads 2
```

### Results

| Sample | Input Read Pairs | Both Surviving | Dropped |
|--------|-----------------|----------------|---------|
| Control_1 | ~21M | 21,258,413 (98.84%) | 0.03% |
| Control_2 | ~21M | 21,569,820 (98.18%) | 0.14% |
| Control_3 | ~22M | 22,440,698 (98.18%) | 0.14% |
| Heat_treated_1 | ~22M | 21,848,773 (98.18%) | 0.14% |
| Heat_treated_2 | ~21M | 21,198,577 (98.18%) | 0.14% |
| Heat_treated_3 | ~22M | 21,840,506 (98.18%) | 0.14% |

### Interpretation
All 6 samples retained over 98% of read pairs after trimming, with 
less than 0.15% of reads discarded. The consistent retention rates 
across both control and heat-treated samples suggest uniform data 
quality. The small proportion of discarded reads is not expected to 
affect downstream RNA mapping or differential expression analysis.

### Troubleshooting
Several samples encountered Java IOException errors during trimming 
due to temporary resource unavailability on the cluster. Each sample 
was re-run individually until successful. All trimmed files were 
verified using SeqKit to ensure completeness before proceeding to 
mapping.

## RNA-seq Mapping

### Tool
HISAT2 v2.2.1

### Rationale
HISAT2 was used to map trimmed RNA-seq reads to the masked genome 
assembly. HISAT2 is specifically designed for RNA-seq data as it can 
detect splice junctions between exons, unlike BWA which is used for 
DNA reads. The resulting BAM files will be used as input for both 
BRAKER3 structural annotation and differential expression analysis.

### Commands
```bash
# Build genome index
hisat2-build \
  /home/ruixi/Genome-analysis/analyses/05_masking_v2/pilon_polished.fasta.masked \
  /home/ruixi/Genome-analysis/analyses/06_rna_mapping/chr3_index

# Map all samples
for sample in Control_1 Control_2 Control_3 \
              Heat_treated_42_12h_1 Heat_treated_42_12h_2 Heat_treated_42_12h_3; do
  hisat2 -p 2 \
    -x /home/ruixi/Genome-analysis/analyses/06_rna_mapping/chr3_index \
    -1 /home/ruixi/Genome-analysis/analyses/01_QC/rna_trimmed/${sample}_f1_trimmed.fq.gz \
    -2 /home/ruixi/Genome-analysis/analyses/01_QC/rna_trimmed/${sample}_r2_trimmed.fq.gz \
    | samtools sort -@ 2 -o /home/ruixi/Genome-analysis/analyses/06_rna_mapping/${sample}.bam
  samtools index /home/ruixi/Genome-analysis/analyses/06_rna_mapping/${sample}.bam
done
```

### Results

| Sample | Primary Mapped | Mapping Rate |
|--------|---------------|--------------|
| Control_1 | 3,346,744 | 7.87% |
| Control_2 | 2,874,551 | 6.66% |
| Control_3 | 3,047,379 | 6.79% |
| Heat_treated_1 | 3,071,846 | 7.03% |
| Heat_treated_2 | 2,957,482 | 6.98% |
| Heat_treated_3 | 3,356,627 | 7.68% |

### Interpretation
The alignment rate for all samples was between 6% and 8%. This is likely because we only assembled chromosome 3, which represents approximately 6.5% of the complete genome (12.4 Mb / 191 Mb). RNA-seq sequencing data is derived from genes across the entire genome, therefore only reads from chromosome 3 were expected to align.

## Read Counting

### Tool
featureCounts (Subread v2.1.1)

### Rationale
featureCounts was used to count the number of RNA-seq reads mapping 
to each annotated gene. The count table is required as input for 
DESeq2 differential expression analysis.

### Command
```bash
featureCounts \
  -T 2 \
  -p \
  -a /home/ruixi/Genome-analysis/analyses/06_annotation_v2/braker.gtf \
  -o /home/ruixi/Genome-analysis/analyses/08_read_counting/counts.txt \
  /home/ruixi/Genome-analysis/analyses/06_rna_mapping/Control_1.bam \
  /home/ruixi/Genome-analysis/analyses/06_rna_mapping/Control_2.bam \
  /home/ruixi/Genome-analysis/analyses/06_rna_mapping/Control_3.bam \
  /home/ruixi/Genome-analysis/analyses/06_rna_mapping/Heat_treated_42_12h_1.bam \
  /home/ruixi/Genome-analysis/analyses/06_rna_mapping/Heat_treated_42_12h_2.bam \
  /home/ruixi/Genome-analysis/analyses/06_rna_mapping/Heat_treated_42_12h_3.bam
```

### Parameters
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `-T` | 2 | Number of threads |
| `-p` | - | Paired-end mode, counts fragments instead of reads |
| `-a` | `braker.gtf` | Gene annotation file from BRAKER3 |
| `-o` | `counts.txt` | Output count table |

### Results
| Metric | Value |
|--------|-------|
| Total genes | 1,511 |
| Output file | `counts.txt` |

### Interpretation
featureCounts successfully generated a count table with 1,511 genes 
and 6 samples (3 Control, 3 Heat-treated). The count table contains 
the number of reads mapping to each gene for each sample, which is 
used as input for DESeq2 differential expression analysis.

## Differential Expression Analysis

### Tool
DESeq2 (R package)

### Rationale
DESeq2 was used to identify differentially expressed genes (DEGs) 
between control (20°C) and heat-treated (42°C, 12h) conditions. 
DESeq2 uses negative binomial distribution to model RNA-seq count 
data and corrects for multiple testing using the Benjamini-Hochberg 
method.

### Input
- Count table from featureCounts: `counts.txt`
- 6 samples: 3 Control replicates, 3 Heat-treated replicates

### R Script
```r
library(DESeq2)

# Read counts
counts <- read.table("counts.txt", header = TRUE, skip = 1, row.names = 1)
counts_data <- counts[, 6:11]
colnames(counts_data) <- c("Control_1", "Control_2", "Control_3",
                            "Heat_1", "Heat_2", "Heat_3")

# Sample information
coldata <- data.frame(
  condition = factor(c("Control", "Control", "Control",
                       "Heat", "Heat", "Heat")),
  row.names = colnames(counts_data)
)

# DESeq2 analysis
dds <- DESeqDataSetFromMatrix(countData = counts_data,
                              colData = coldata,
                              design = ~ condition)
dds <- dds[rowSums(counts(dds)) >= 10, ]
dds <- DESeq(dds)
res <- results(dds, contrast = c("condition", "Heat", "Control"))
```

### Results

| Metric | Value |
|--------|-------|
| Total genes analyzed | 1,289 |
| Upregulated (LFC > 0, padj < 0.1) | 260 (20%) |
| Downregulated (LFC < 0, padj < 0.1) | 277 (21%) |
| Total DEGs | 537 (41%) |
| Outliers | 8 (0.62%) |

**Top upregulated genes:**
| Gene | log2FoldChange | padj |
|------|---------------|------|
| g549 | 8.57 | 2.78e-18 |
| g14 | 5.53 | 2.35e-20 |
| g13 | 5.06 | 7.97e-20 |

**Top downregulated genes:**
| Gene | log2FoldChange | padj |
|------|---------------|------|
| g1077 | -6.16 | 2.25e-24 |
| g1343 | -6.49 | 2.61e-09 |
| g1433 | -4.87 | 4.14e-08 |

### Volcano Plot

The volcano plot below shows the distribution of differentially 
expressed genes between heat-treated and control conditions. 
Red points indicate significantly upregulated genes (LFC > 1, 
padj < 0.1), blue points indicate significantly downregulated 
genes (LFC < -1, padj < 0.1), and grey points are not 
significantly differentially expressed.


<img width="800" height="600" alt="volcano_plot" src="https://github.com/user-attachments/assets/2008c92d-b7d4-4d83-a250-de98948049c8" />


### Interpretation
DESeq2 identified 537 DEGs (41%) out of 1,289 analyzed genes, with 
260 upregulated and 277 downregulated after 12 hours of heat treatment 
at 42°C.

The volcano plot shows a symmetric distribution of up and downregulated 
genes, with several highly significant genes showing large fold changes 
(LFC > 5). The similar number of upregulated (260) and downregulated (277) 
genes suggests that heat stress affects gene expression in both directions.

These results are based on chromosome 3 only, which represents 
approximately 6.5% of the complete genome. The DEG proportion (41%) 
is slightly higher than the paper's reported 37.44%, which could 
reflect the specific gene content of chromosome 3 or differences in 
the annotation used.

## Conclusions

This project re-analyzed the genomic and transcriptomic data from 
Zhou et al. (2023) for chromosome 3 of *Niphotrichum japonicum*, 
a heat-tolerant moss species.

### Genome Assembly and Quality
A chromosome-level assembly of chromosome 3 was successfully generated 
using Flye with Nanopore long reads, resulting in 16 contigs with a 
total length of 12.4 Mb and an N50 of 2.4 Mb. The assembly was polished 
using Pilon with Illumina short reads, improving accuracy while 
maintaining the same number of contigs. Assembly quality was confirmed 
by QUAST and BUSCO (8.7% completeness), which is consistent with 
expectations for a single chromosome representing ~6.5% of the complete 
genome.

### Repeat Content
RepeatMasker identified 16.08% of the assembly as repetitive elements, 
with LTR retrotransposons (Gypsy/DIRS1 and Ty1/Copia) as the dominant 
repeat types, consistent with the original paper which reported LTR 
elements as the major transposable element component.

### Gene Annotation
Structural annotation with BRAKER3 predicted 1,511 genes with a gene 
density of 12.19 genes/100 kb, slightly lower than the paper's reported 14.39 genes/100 kb.
Functional annotation with eggNOGmapper successfully annotated 73.5% of predicted proteins (1,393/1,894), suggesting that most predicted genes have homologs in related organisms.

### Heat Stress Response
Differential expression analysis revealed 537 DEGs (41%) out of 1,289 
analyzed genes, with 260 upregulated and 277 downregulated after 12 
hours of heat treatment at 42°C. This is slightly higher than the original 
paper's reported 37.44%. The similar number of upregulated (260) and 
downregulated (277) genes indicates that heat stress affects gene expression 
in both directions on chromosome 3.

### Comparison with Original Paper
Our results differ from the original paper. This is because we only analyzed chromosome 3, not the entire genome:

| Metric | Our result (chr3) | Paper (complete genome) |
|--------|------------------|------------------------|
| Assembly size | 12.4 Mb | 191.61 Mb |
| GC content | 41.65% | 41.86% |
| Gene density | 12.19 genes/100 kb | 14.39 genes/100 kb |
| Repeat content | 16.08% | 34.74% |
| BUSCO completeness | 8.7% | ~97% |
| DEG proportion | 41% | 37.44% |

### Limitations
- Only chromosome 3 was analyzed, limiting the scope of conclusions
- RNA-seq mapping rate was low (6-8%) due to single chromosome assembly
- Repeat masking may be incomplete due to a limited custom repeat library


## Questions for Grade 4

### Reads Quality Control

**1. How is the quality of your data?**

The quality of both the Illumina genomic and RNA-seq data is high. 
FastQC showed that per base sequence quality scores remained consistently 
in the green zone (Q35-36) throughout the read length, with no poor 
quality sequences detected in any of the 6 samples. GC content of the 
genomic data (41%) is close to the reported genome GC content (41.86%). 
No adapter contamination was detected in any sample.

**2. What can generate the "fails" in FastQC that you observe in your 
data? Can these cause any problems during subsequent analyses?**

Three warnings were observed:
- **Per base sequence content**: The first ~9 bases show fluctuation in nucleotide composition, which is a known artefact of random priming during Illumina library preparation and is not a concern for downstream analyses.
- **Sequence Length Distribution**: Read lengths range from 30-150 bp, which is normal for this paired-end library type.
- **Sequence Duplication Levels**: ~67% of sequences would remain after deduplication. In whole genome sequencing, this level of duplication is expected due to the high sequencing depth (multiple reads covering the same genomic regions) and does not indicate a technical problem.

None of these warnings are expected to cause problems in downstream analyses.

---

### Reads Preprocessing

**3. How many reads have been discarded after trimming?**

6,777 read pairs (0.03%) were discarded after Trimmomatic trimming. 
98.84% of read pairs survived as both surviving pairs.

**4. How can this affect your future analyses and results?**

The minimal number of discarded reads (0.03%) has a negligible impact 
on downstream analyses. The high retention rate ensures sufficient 
coverage for genome polishing with Pilon. If more reads had been 
discarded, it could reduce sequencing coverage and potentially affect 
assembly quality.

**5. How is the quality of your data after trimming?**

Data quality remained high after trimming. Per base sequence quality 
scores stayed in the green zone (Q35-36), GC content remained at 41%, 
and no poor quality sequences were detected. The minimum read length 
increased from 30 bp to 36 bp (MINLEN:36 parameter). The difference 
between the results before and after pruning was minimal, indicating 
that the original data itself was of good quality.

**6. What quality threshold did you choose for the leading/trailing/
slidingwindow parameters, and why?**

Standard parameters from Trimmomatic documentation were used:
- LEADING:3 and TRAILING:3 — removes bases with quality below Q3 
  from read ends
- SLIDINGWINDOW:4:15 — cuts when average quality in a 4bp window 
  falls below Q15
- MINLEN:36 — removes reads shorter than 36 bp

These conservative thresholds were chosen because the raw data was 
already of high quality, so aggressive trimming was not necessary.

---

### Genome Assembly

**7. What information can you get from the plots and reports given by 
the assembler (if you get any)?**

Flye provides assembly statistics in the final log and 
`assembly_info.txt`:
- Total assembly length (12.4 Mb)
- Number of contigs (16)
- N50 (2.4 Mb)
- Mean coverage (598x)

These statistics give information about assembly continuity and 
completeness. The high N50 and low contig number suggest good 
assembly quality.

**8. What intermediate steps generate informative output about the 
assembly?**

Flye generates informative output at several stages:
- **Configure stage**: reports total read length, reads N50/N90, 
  and minimum overlap
- **Assembly stage**: reports number of disjointigs assembled
- **Repeat stage**: reports aligned read sequence percentage (92.7%)
- **Contigger stage**: reports number of contigs generated 
  (87 initially)
- **Polishing stage**: reports alignment error rate and final 
  assembly statistics

The draft assembly in `00-assembly/draft_assembly.fasta` is also 
informative, showing the assembly before internal polishing 
(53 contigs, 21.6 Mb).

**9. How many contigs do you expect? How many do you obtain?**

We expected a small number of contigs. 16 contigs with a total 
length of 12.4 Mb is what we obtained. I am not sure if this is the expected number.

**10. Do you expect the same result between different assemblers, for 
the same data? If you tried different assemblers, what differences do 
you see in the result and why do you think that is?**

No, different assemblers would likely produce different results even 
with the same data. Different assemblers use different algorithms. 
Differences would be seen in contig number, N50, total assembly length, 
and how repetitive regions are handled. Only Flye was used in this project, so no direct 
comparison was made.

**11. What are the k-mers? What are the problems and benefits of 
choosing a small or a large k-mer?**

K-mers are substrings of length k from a DNA sequence.

**Small k (e.g., k=15):**
- Benefits: higher sensitivity, works with lower coverage
- Problems: more false overlaps, harder to resolve repeats

**Large k (e.g., k=31):**
- Benefits: more specific, better at resolving unique regions
- Problems: requires higher coverage, more sensitive to sequencing 
  errors

**12. Some assemblers can include a read-correction step before doing 
the assembly. What is this step doing?**

Read correction identifies and corrects sequencing errors in the raw 
reads before assembly by comparing reads. If multiple reads are identical 
at a specific base, but one read differs, that differing base is likely 
a sequencing error and needs correction. This is especially important 
for Nanopore reads which have higher error rates (~5-15%) compared to Illumina reads (~0.1%).

---

### Assembly Evaluation

**13. How does your assembly compare with the reference assembly? 
What could have caused the differences?**

Compared to the complete genome assembly in the original paper (191.61 Mb, 14 chromosomes, contig N50 6.60 Mb), our chromosome 3 assembly (12.4 Mb, 16 contigs, N50 2.4 Mb) is smaller and more fragmented. Differences could be caused by:

- We only assembled a subset of the data (chromosome 3 only)
- Repetitive regions that could not be fully resolved
- The --genome-size parameter (16m) may have been slightly underestimated

**14. Do you think your assembly is better/worse than the public one?**

Our assembly is worse than the published assembly because:
- The published assembly covers the complete genome (191 Mb) while 
  ours covers only part of chromosome 3 (12.4 Mb)
- The published assembly used Hi-C scaffolding to achieve 
  chromosome-level assembly, while ours consists of 16 contigs
- The published BUSCO completeness is ~97% while ours is 8.7%

However, the GC content of our assembly (41.65%) is close to the published value (41.86%), 
suggesting that the sequence composition is similar at the base level.

---

### Annotation

**15. What types of features are detected by the software? Would you 
trust the prediction of some features over others and why?**

BRAKER3 predicts gene structures including genes, transcripts, exons, CDS (coding sequences), introns, and start/stop codons.
Predictions supported by both RNA-seq expression evidence and protein homology are more reliable, as they have two independent lines of evidence. Complete gene structures with proper start and stop codons are also more trustworthy than partial predictions, as incomplete gene structures may indicate assembly gaps or annotation errors.
On the other hand, predictions with no RNA-seq or protein support are less reliable, as are very short genes or single-exon genes located in repetitive regions, which may represent annotation artefacts.

**16. How can you evaluate the quality of the obtained functional 
annotation?**

Quality can be evaluated by:
- **Annotation rate**: 73.5% of proteins (1,393/1,894) received 
  functional annotations
- **E-value distribution**: lower e-values indicate more reliable 
  annotations
- **GO term coverage**: diversity of biological processes represented


**17. How many features of each kind are detected in your contigs? 
Do you detect the same number of features as the authors? How do 
they differ?**

| Feature | Our result (chr3) | Paper (complete genome) |
|---------|------------------|------------------------|
| Genes | 1,511 | 26,898 |
| Proteins | 1,894 | 26,898 |
| Gene density | 12.19 genes/100kb | 14.39 genes/100kb |

We detect fewer genes because we only assembled chromosome 3 (~6.5% 
of genome). Gene density is slightly lower, which may be due to different annotation methods or the use of only a subset of the genome.

**18. How many genes are annotated as 'hypothetical protein'? Why is 
that so? How would you tackle that problem?**

In our eggNOGmapper functional annotation, no genes were explicitly annotated as 'hypothetical protein'. Genes without functional annotations (26.5% of predicted proteins, 501/1,894) simply received no annotation rather than being labeled as hypothetical. These unannotated genes may be unique to N. japonicum, too diverged from characterized proteins, or may represent incorrect gene predictions.

To tackle this problem:
- Use more comprehensive protein databases (UniProt, NR)
- Use structural prediction tools (AlphaFold2)
- Perform experimental validation (RNA-seq, proteomics)

---

### Mapping

**19. What percentage of your reads map back to your contigs? Why do 
you think that is?**

6-8% of RNA-seq reads mapped to our assembly (Control: 7.87%, 6.66%, 6.79%; Heat-treated: 7.03%, 6.98%, 7.68%). This low mapping rate is expected because we only assembled chromosome 3 (~6.5% of the complete genome). RNA-seq reads originate from genes across the entire genome, so only reads from chromosome 3 genes are expected to map.

**20. What do you interpret from your read coverage differences 
across the genome?**

Coverage differences can indicate:
- **High coverage**: repetitive elements or highly expressed genes
- **Low coverage**: unique sequences or poorly expressed regions
- **No coverage**: assembly gaps or regions absent from RNA-seq samples

**21. Do you see big differences between replicates?**

No, mapping rates are consistent across replicates:
- Control: 7.87%, 6.66%, 6.79%
- Heat-treated: 7.03%, 6.98%, 7.68%

---

### Read Counting

**22. What is the distribution of the counts per gene (plot a 
histogram of read counts per gene)? Are most genes expressed? How 
many counts would indicate that a gene is expressed?**

<img width="963" height="587" alt="Rplot01" src="https://github.com/user-attachments/assets/04308027-782e-4e59-94cb-0e23e8e19d2e" />
The histogram shows a bimodal distribution. A large peak at 0 indicates that many genes have no reads mapped, likely because we only assembled chromosome 3 and the mapping rate is low (6-8%). The remaining genes show an approximately normal distribution on the log10 scale (centered around log10 = 3, corresponding to 1000 counts).
A gene is generally considered expressed if it has at least 5-10 counts per sample. DESeq2 filtered out genes with fewer than 10 total counts across all samples, leaving 1,289 out of 1,511 genes (85%) for differential expression analysis.

---

### Expression Analyses

**23. If your expression results differ from those in the published 
article, why could it be?**

Our results (41% DEGs) are slightly higher than the paper (37.44%). 
Differences could be due to:
- We only analyzed chromosome 3, not the complete genome
- Different annotation used (BRAKER3 vs paper's annotation)
- We only compared control vs 12h heat treatment, while the paper 
  compared multiple time points (1h, 3h, 6h, 12h)

**24. How do the different samples and replicates cluster together?**

<img width="800" height="600" alt="PCA_plot" src="https://github.com/user-attachments/assets/8802a998-ee8f-4b97-8749-53e89c0996a0" />

The PCA plot shows clear separation between Control and Heat-treated samples along PC1 (67% variance explained), confirming that heat treatment has a strong effect on gene expression. Heat-treated replicates cluster tightly together, indicating good reproducibility. However, one Control replicate appears as an outlier (separated along PC2), which may explain some of the variation observed in the differential expression analysis. PC1 and PC2 together explain 87% of the total variance.

**25. How did you sort your differential expression results? Why?**

Results were sorted by log2FoldChange to identify the most strongly up and downregulated genes. The top upregulated gene (g549, LFC = 8.57) and top downregulated gene (g1077, LFC = -6.16) were identified this way. Sorting by fold change is useful because large fold changes are more likely to be biologically meaningful. Alternatively, results can also be sorted by adjusted p-value to prioritize statistical significance over effect size.

**26. Do you need a normalization step? What would you normalize 
against? Does DESeq do it?**

Yes, standardization is necessary because different samples may have 
different sequencing depths and library sizes, otherwise it would 
lead to biases in comparisons between different conditions. DESeq2 performs 
normalization automatically using the median-of-ratios method, which 
accounts for sequencing depth and RNA composition differences between 
samples. This is done internally when running `DESeq(dds)`.

**27. What would you do to increase the statistical power of your 
expression analysis?**

To increase statistical power:
- **More replicates**: we only have 3 replicates per condition
- **More time points**: comparing multiple heat treatment durations 
  as in the original paper (1h, 3h, 6h, 12h)
- **Complete genome assembly**: using the full genome would include 
  more genes
- **Deeper sequencing**: more reads per sample would improve 
  detection of lowly expressed genes
- **Better annotation**: improved gene models would reduce false 
  negatives


## Questions for grade 5  

## Assembly Evaluation with Merqury

### Tool
Merqury v20240628

### Rationale
Merqury evaluates assembly quality by comparing k-mers in the raw 
reads against k-mers in the assembly. Unlike reference-based methods, 
Merqury uses the raw reads as "ground truth" to assess assembly 
completeness and accuracy without needing a reference genome.

### Commands
```bash
# Step 1: Build meryl k-mer database from Nanopore reads (k=15)
meryl count k=15 \
  chr3_clean_nanopore.fq.gz \
  output chr3_15mers.meryl

# Step 2: Build meryl k-mer database from Illumina reads (k=21)
meryl count k=21 \
  chr3_illumina_R1.fastq.gz \
  chr3_illumina_R2.fastq.gz \
  output chr3_illumina_21mers.meryl

# Step 3: Build assembly k-mer database
meryl count k=21 \
  pilon_polished.fasta \
  output pilon_polished_21mers.meryl

# Step 4: Find k-mers only in assembly (error k-mers)
meryl difference \
  pilon_polished_21mers.meryl \
  chr3_illumina_21mers.meryl \
  output pilon_only_kmers.meryl

# Step 5: Calculate statistics
meryl statistics pilon_polished_21mers.meryl
meryl statistics pilon_only_kmers.meryl
```

### K-mer distribution (Nanopore reads, k=15)


<img width="800" height="600" alt="kmer_distribution" src="https://github.com/user-attachments/assets/be79494e-8a8a-4a9a-bc98-7c9654c55203" />


The 15-mer frequency distribution from Nanopore reads shows a steep 
peak at low multiplicities (2-20x) followed by a flat distribution. 
This is characteristic of Nanopore data due to its higher error rate, 
which generates many unique error k-mers appearing only once or twice. 
The true genome k-mers are expected around the mean coverage depth 
(598x) but are difficult to distinguish due to the high error rate.

### QV and Completeness Results (Illumina k-mers, k=21)

| Metric | Value |
|--------|-------|
| Assembly distinct k-mers | 11,517,273 |
| Error k-mers (assembly only) | 366,010 |
| Completeness | 96.82% |
| QV score | 14.98 |

### Interpretation

**Completeness (96.82%):**
96.82% of the assembly k-mers are supported by Illumina reads. The remaining 3.18% of k-mers were found only in the assembly and not in the Illumina reads, which may represent assembly errors, regions with insufficient Illumina coverage, or sequences specific to the Nanopore reads.

**QV score (14.98):**
The QV score of ~15 indicates approximately 3 errors per 100 bp. This is lower than the typical high-quality assembly threshold (QV > 40), which is expected because:
- The base assembly was generated from Nanopore reads, which have 
  a higher error rate than Illumina reads
- Only one round of Pilon polishing was performed
- The QV is being evaluated using Illumina reads against a 
  Nanopore-based assembly

**Nanopore vs Illumina k-mer analysis:**
The Nanopore k-mer distribution was not suitable for QV calculation 
due to the high error rate of Nanopore sequencing, which produces 
many unique error k-mers. Illumina reads were used instead as they 
have much lower error rates (~0.1%), providing a more reliable 
for assembly evaluation.

### Note
The Merqury spectra-cn plots could not be generated due to a 
compatibility issue between the assembly meryl database format and 
the Merqury plot script. QV and completeness were calculated 
manually using meryl statistics.

### Discussion

**1. What is a k-mer and why is it useful in assembling genomes?**

A k-mer is a substring of length k from a DNA sequence. For example, 
with k=15, every possible 15 nucleotide substring is a k-mer. K-mers 
are useful in genome assembly because they allow us to:
- Identify overlaps between reads without aligning full sequences
- Estimate genome size and ploidy from the frequency distribution
- Evaluate assembly quality by comparing k-mers in raw reads versus 
  the assembly

**2. What does your k-mer distribution look like? Is it different from your expectations?**

<img width="800" height="600" alt="kmer_distribution" src="https://github.com/user-attachments/assets/c336a990-d0a6-4455-8e07-2f87a71d36d2" />

The 15-mer distribution from Nanopore reads shows a very steep peak at low multiplicities (2-20x) that rapidly decreases and flattens out at higher multiplicities. This differs from the typical bimodal distribution seen with Illumina data, where a clear peak at the mean coverage depth is visible. The steep low-multiplicity peak is characteristic of Nanopore data due to its higher error rate (~10-15%), which generates many unique error k-mers that appear only once or twice. The true genome k-mers are expected around the mean coverage depth (598x) but are not clearly visible due to the dominance of error k-mers. When Illumina reads (k=21) were used instead, the results were more interpretable, giving a completeness estimate of 96.82%.

**3. Why does Merqury use raw reads and not the assembly as "ground truth"?**

Merqury uses raw reads as "ground truth" because the assembly is derived 
from the reads and may contain errors, collapsed repeats, or missing 
regions. The raw reads represent the actual sequenced DNA and are 
therefore a more reliable reference for evaluating assembly quality. 
If the assembly were used as ground truth, errors in the assembly would 
not be detected. By comparing assembly k-mers against raw read k-mers, 
Merqury can identify k-mers present in the assembly but absent in the 
reads, which likely represent assembly errors.

**4. Why is choosing k important?**

Choosing k is important because it affects the specificity and 
sensitivity of k-mer analysis. A small k (e.g., k=15) means shorter 
sequences that occur more frequently by chance, leading to more false 
overlaps and difficulty distinguishing unique regions from repeats. 
A large k (e.g., k=31) provides more specificity but requires higher 
coverage to observe all k-mers. We used k=15 for Nanopore and k=21 
for Illumina, as Illumina data has lower error rates and can support 
larger k values.

## Synteny Analysis with Ceratodon purpureus

### Tool
BLAST+ v2.17.0 and D-Genies (online)

### Rationale
Synteny analysis was performed to compare the genomic structure of 
chromosome 3 of *N. japonicum* with the genome of the related moss 
species *Ceratodon purpureus*. Both species are mosses and share a 
common ancestor, so conserved syntenic blocks are expected between 
their genomes. The original paper (Zhou et al. 2023) also performed 
synteny analysis with *C. purpureus* (Figure 2C).

### Commands
```bash
# Make BLAST database
makeblastdb \
  -in C_purpureus.fna \
  -dbtype nucl \
  -out C_purpureus_db

# Run BLAST
blastn \
  -query pilon_polished.fasta \
  -db C_purpureus_db \
  -outfmt 6 \
  -num_threads 2 \
  -evalue 1e-10 \
  -out synteny_blast.txt
```

### Results
- Total BLAST hits: 8,601
- Visualization performed using D-Genies with minimap2


<img width="800" height="600" alt="map_pilon_polished_to_C_purpureus" src="https://github.com/user-attachments/assets/3c3e8d89-d75c-4f28-a018-f77ca4aa1e12" />


### Interpretation
Although our scatter plot did not reveal clear homologous segments—likely due to the fragmented nature of our contig-level assembly—the original study reported extensive homology between the chromosomes of *C. purpureus* and *N. japonicum*. 

The scattered yellow dots in the plot likely reflect low similarity alignments due to repetitive sequences or assembly fragmentation, rather than true orthologous relationships. Notably, the vertical alignment clusters at approximately 80–100 Mb on CM026424.1 indicate the presence of a region rich in repetitive sequences—possibly rDNA arrays or transposon-dense sites—where multiple contigs converge at the same reference coordinates.

The sparse and low-consistency signals in most areas of the figure also demonstrate the limitations of our current assembly. More continuous assemblies are needed to draw more robust conclusions about homology and structural degree.

### Discussion

**1. If two regions share many homologous genes but in different orders, are they syntenic? Why/why not?**

No, they are not syntenic. Synteny requires not only the presence of 
homologous genes but also the conservation of their order and orientation 
along the chromosome. Regions with homologous genes in different orders 
have undergone chromosomal rearrangements such as inversions or 
translocations since their divergence from a common ancestor. True 
synteny implies that the genomic organization has been conserved 
throughout evolution.

**2. Why is gene order (and not just sequence similarity) important for identifying evolutionary relationships?**

Gene order provides information about chromosomal evolution that sequence 
similarity cannot reveal. Conserved gene order between species 
suggests that this genomic region has been under selective pressure to 
maintain its organization, possibly due to co-regulation of adjacent 
genes or functional constraints. Additionally, chromosomal rearrangements 
are relatively rare events, so shared gene order is strong evidence of 
common ancestry. Sequence similarity alone cannot distinguish between 
homology from a common ancestor and independent acquisition, whereas 
conserved gene order is a more reliable indicator of true evolutionary relationships.

**3. What does it imply if two syntenic blocks are conserved between two distantly related organisms?**

Conserved syntenic blocks between distantly related organisms suggest 
that this genomic organization has been maintained by natural selection 
throughout a long evolutionary history. It implies that the gene order 
in these blocks is functionally important, possibly because the genes 
are co-regulated, or their protein products interact, and rearrangement 
of this region may therefore be deleterious. It also provides 
evidence of a common ancestral genome organization that predates 
the divergence of these two lineages.

**4. In your synteny analysis with a related genome, what syntenic blocks did you find? What does it suggest?**

Our BLAST analysis against Ceratodon purpureus identified 8,601 hits. However, the D-Genies dot plot did not reveal clear syntenic blocks, likely due to the fragmented nature of our contig-level assembly — continuous diagonal lines, which would indicate conserved collinearity, were absent. The alignments observed were largely sparse and low-similarity, with a notable vertical cluster at ~80–100 Mb on CM026424.1, suggesting a repeat-rich region where multiple contigs converge on the same reference coordinates.
That said, the original study reported extensive synteny between N. japonicum and C. purpureus chromosomes. A more contiguous chromosome-level assembly would be required to properly visualize and confirm syntenic relationships between these two moss species.



# Time frame
## Checkpoints(from course schedule)
|Date    |Goal                                       |
|--------|-------------------------------------------|
| 10 Apr | Project plan                              |
| 15 Apr | Genome assembly complete                  |
| 16 Apr | Compulsory lab: Genome assembly           |
| 21 Apr | Genome polishing + assembly evaluation    |
| 24 Apr | Genome masking                            |
| 28 Apr | Compulsory lab: Annotation                |
| 5 May  | Annotation complete                       |
| 8 May  | RNA trimming                              |
| 11 May | Compulsory lab: RNA mapping               |
| 13 May | Read counting                             |
| 19 May | Compulsory lab: DE analysis               |
| 22 May | Wiki complete                             |
| 26 May | Project presentation                      |

## Plan for long running times
The following steps require long computation times and should be submitted as **batch jobs** on UPPMAX (sbatch), not run interactively:

| Step                  | Software      | Estimated time      |
|-----------------------|---------------|---------------------|
| Genome assembly       | Flye          | ~48h (1-2 cores)    |
| Assembly polishing    | Pilon         | ~24h (2 cores, including read mapping)      |
| Repeat masking        | RepeatMasker  | ~8h (2 cores) |
| Structural annotation | BRAKER3       | ~24h RNA mapping + ~8h annotation (1 core)     |
| RNA-seq read counting | featureCounts | ~12h (1 core)       |

# Data management plan

## Storage locations
- **Raw data**: stored in `/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/` (do NOT copy, use soft links only)
- **Working directory**: `/home/ruixi/Genome-analysis/`
- **Large intermediate files** (e.g. BAM files): `/proj/uppmax2026-1-61/nobackup/work/ruixi/`
- **Home directory quota**: 32 Gb — monitor regularly with `uquota -u ruixi`

## Directory structure
```
Genome-analysis/
├── raw_data/
│   ├── genomics_chr3/          # soft links to Nanopore, Illumina, Hi-C reads
│   ├── transcriptomic/         # soft links to RNA-seq data
│   └── whole_genome/           # soft links to WGS Illumina data
├── analyses/
│   ├── 01_QC/                  # FastQC reports, trimmed reads
│   ├── 02_assembly/            # Flye assembly results (v1 and v2)
│   ├── 03_polishing/           # BWA + Pilon results (v1)
│   ├── 03_polishing_v2/        # BWA + Pilon results (v2, final)
│   ├── 04_evaluation/          # QUAST + BUSCO results
│   ├── 05_masking/             # RepeatMasker results (v1)
│   ├── 05_masking_v2/          # RepeatMasker results (v2, final)
│   ├── 06_annotation/          # BRAKER3 results (--skipOptimize)
│   ├── 06_annotation_v2/       # BRAKER3 results (final, 8 cores)
│   ├── 06_rna_mapping/         # HISAT2 mapping results
│   ├── 07_functional_annotation/ # eggNOGmapper results
│   ├── 08_read_counting/       # featureCounts results
│   ├── 09_merqury/             # Merqury assembly evaluation
│   └── 10_synteny/             # Synteny analysis with C. purpureus
├── code/                       # all sbatch scripts
├── bin/
│   └── augustus_config/        # AUGUSTUS configuration files
├── data/
│   └── reference/              # C. purpureus protein sequences
└── resources/
    └── eggnog-mapper/          # eggNOG database symlinks
```

