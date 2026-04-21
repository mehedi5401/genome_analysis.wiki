# Aim
Identifying what genes allow E. faecium to grow in human blood by different profiling techniques based on RNA-Seq and Tn-Seq. ([Zhang et. al. 2017](https://pubmed.ncbi.nlm.nih.gov/29162049/))


# Method
- E. faecium genome assembly from reads
- Differential gene expression of E. faecium on human serum against rich medium using RNA-Seq data.
- Identification of genes that contribute to survival and growth in human serum using Tn-Seq data.

# Project plan

## Step 1: Genome Assembly
- Description: Assembling of raw long read fragments from PacBio sequencing machine into E. faecium genome.
- Tools: Canu
- Input: Raw PacBio long reads genomic data
- Output: Assembled whole genome.
- Estimated Execution Time: 4h
- Space: around 2GB

## Step 2: Assembly Evaluation
- Description: Ensuring the correctness. Different tool provides different checks.
- Tools: QUAST, BUSCO, MUMmerplot
- Input:
- - Assembled whole genome
- - A reference genome for mummerplot
- Output:
- - QUAST report — contig count, lengths, N50
- - BUSCO report — gene completeness score
- - MUMmerplot — dot plot vs reference genome
- Estimated Time: 4h

## Step 3: Annotation
- Description: Performing gene prediction and annotaion.
- Tools: Prokka
- Input: Assembled genome
- Output: Annotated genome
- Estimated Time: 4 hours

## Step 4: RNA-seq Quality Check
- Description: Checking for shorter reads, adapter presence
- Tools: FastQC
- Input:  Raw RNA reads in both blood and serum.
- Output: quality reports
- Estimated Time: 4 hours

## Step 5: RNA-seq Trimming
- Description: If step 4 shows adapter presences, trimming is required. Once trimming is done step 4 repeated for trimmed data
- Tools: Trimmomatic
- Input: Raw RNA reads in both blood and serum.
- Output: Trimmed RNA reads for both blood and serum.
- Estimated Time: 4 hours
- Space: Similar to raw input

## Step 6: RNA-seq Mapping
- Description: Mapping the RNA sequences to assembled and annotated genome from step 3 seperately for blood and serum
- Tools: BWA, SAMtools
- Input: Annotated genome, raw/trimmed RNA sequences in blood and serum
- Output: Mapped files i.e. bam files and 6x counts.txt
- Estimated Time: 4h
- Space: Large space required

## Step 7: Read Counting
- Description: Counting mapped RNA sequences to genome for blood and serum
- Tools: HTSeq
- Input: RNA mapped files for blood and serum
- Output: Counts for blood and serum
- Estimated Time: 4 hours
- Space: Large space required

## Step 8: Differential Expression Analysis
- Tools: DESeq2
- Input: Counts for blood and serum
- Output: Expression analysis report
- Estimated Time: 4 hours

# Flowchart

<img alt="project_plan_flowchart_v4" src="https://github.com/user-attachments/assets/2f3f8a86-8c1a-458b-9940-12a900c29c1c" />

# Project Organization Plan

```
genome_analysis
├── code
│   ├── annotation
│   ├── assembly_evaluation
│   │   ├── multi_reads_assembly
│   │   └── pacbio
│   ├── counting
│   │   └── rnaseq
│   ├── data_quality_analysis
│   │   └── trimmed
│   ├── differential_expression
│   │   └── rnaseq
│   ├── genom_assembly
│   ├── mapping
│   └── trimming
│       └── transcriptomics
│           └── rna_seq
├── data
│   ├── assembly_evaluation
│   │   └── mummerplot_ref
│   └── trimming
│       └── adapters
└── output
    ├── annotation
    ├── assembly
    │   └── PacBio
    │       ├── 00-assembly
    │       ├── 10-consensus
    │       ├── 20-repeat
    │       ├── 30-contigger
    │       └── 40-polishing
    ├── assembly_evaluation
    │   └── pacbio
    │       ├── busco
    │       │   └── busco_results
    │       │       ├── logs
    │       │       ├── prodigal_output
    │       │       │   └── predicted_genes
    │       │       │       └── tmp
    │       │       └── run_lactobacillales_odb10
    │       │           ├── busco_sequences
    │       │           │   ├── fragmented_busco_sequences
    │       │           │   ├── multi_copy_busco_sequences
    │       │           │   └── single_copy_busco_sequences
    │       │           └── hmmer_output
    │       ├── mummer
    │       └── quast
    │           ├── aligned_stats
    │           ├── basic_stats
    │           ├── contigs_reports
    │           │   └── minimap_output
    │           ├── genome_stats
    │           └── icarus_viewers
    ├── counting
    │   └── rnaseq
    ├── differential_expression
    │   └── rnaseq
    ├── mapping
    │   └── genome_index
    └── qc
        ├── genomics
        │   ├── raw_illumina
        │   └── trimmed_illumina
        └── transcriptomics_data
            ├── BHI
            ├── multiqc
            │   └── rnaseq_multiqc_report_data
            ├── Serum
            └── trimmed_rna_seq
                ├── BHI
                ├── multiqc
                │   └── rnaseq_multiqc_report_data
                └── Serum
```

# Schedule checkpoints

### Day 1
*  Step 1: Run the assembly
*  Step 4, 5: Run RNA quality check and start trimming

### Day 2
*  Step 2: Genome Evaluation
*  Step 3: Genome Annotation
*  Step 4: Trimmed RNA quality check

### Day 3
*  Step 6: Mapping

### Day 4
*  Step 7: Counting

### Day 5
*  Step 8: Differential Expression check
