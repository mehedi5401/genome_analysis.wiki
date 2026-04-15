Project Plan for: Identifying what genes allow E. faecium to grow in human blood by different profiling techniques based on RNA-Seq and Tn-Seq. (Zhang et al. 2017)

<img alt="project_plan_flowchart_v4" src="https://github.com/user-attachments/assets/2f3f8a86-8c1a-458b-9940-12a900c29c1c" />

## Step 1: Genome Assembly
- Tools: Canu
- Input: PacBio raw subreads genomic data — 6x .fastq.gz
- Output: E745.contigs.fasta
- Time: 4h
- Space: Large space required

## Step 2: Assembly Evaluation
- Tools: QUAST, BUSCO, MUMmerplot
- Input: E745.contigs.fasta + reference genome .fasta
- - QUAST report — contig count, lengths, N50
- - BUSCO report — gene completeness score
- - MUMmerplot — dot plot vs reference genome
- Time: 4h total

## Step 3: Annotation
- Tools: Prokka
- Input: E745.contigs.fasta
- Output: E745.gff, E745.fasta, E745.faa
- Time: 4 hours

## Step 4: RNA-seq Quality Check
- Tools: FastQC
- Input: trim_paired + trim_single .fastq.gz
- Output: quality reports
- Time: 4 hours

## Step 5: RNA-seq Trimming
- Tools: Trimmomatic
- Input: Raw RNA-seq .fastq.gz from RNA-Seq_BH and RNA-Seq_Serum 
- Output: trim_paired_.fastq.gz, trim_single_.fastq.gz
- Time: 4 hours
- Space: Similar to raw input

## Step 6: RNA-seq Mapping and Read Counting
- Tools: BWA, SAMtools, HTSeq
- Input: trimmed trancriptomic data .fastq.gz + E745.fasta + E745.gff
- Output: 6x .bam files and 6x counts.txt
- Time: 4+4 hours
- Space: Large space required
- Samples: RNA-Seq_BH and RNA-Seq_Serum both analysis can be run parallel

## Step 7: Differential Expression Analysis
- Tools: DESeq2
- Input: 6x counts.txt from Step 6
- Output: serum_vs_BHI.csv
- Time: 4 hours


