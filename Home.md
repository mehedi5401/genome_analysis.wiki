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

### Result

#### Differential expression analysis
![](2026-05-18_01-47.png)

1.
Paper: Glucose is only free carbohydrate in serum
Analysis: G: Carbohydrate transport & metabolism is upregulated

2.
Paper: Lower growth rate in serum vs BHI
Analysis: J: Translation downregulated

3.
Non-essential pathways scaled back in serum
I: Lipid transport & metabolism downregulated

4.
Paper: genes involved in the biosynthesis of purine and pyrimidine nucleotides (guaB, purA, pyrF, pyrK_2, purD,
purH, purL, purQ, purC) 
F: Nucleotide transport & metabolism upregulated

5.
Paper: Notably, a single prophage was expressed at higher levels during growth in serum than in rich medium
L: Replication & repair upregulated

# Discussion

### Reads quality control
1. How is the quality of your data?
> genome-seq
- Illumina: All fastqc check passed
- PacBio: Median 4k sequence length, GC content around 40%, normally distributed, 6 files contain around 20k reads per file, Q score around Q10
- bases sequences distribution roughtly equivalent
- 0 N content, around 10% adapter content
- Nanopore: quality check skipped

> RNA-seq
- Raw RNA seq:
-- total sequences: ?? in 6 files each medium BH and Serum
-- 80%  or on Avg 20M of avg 25M sequences are duplicates
-- 45% GC contents
-- 25M sequences per file, for both BH and Serum
-- Phred scores around 35%
-- All samples have sequences of a single length (100bp)
-- around 40% adapter content
-- out of 25M sequences around 1M reads has phred score (per sequence) < 30
-- per base phred score varies 30-40
-- Per Base Sequence Content: No significant spike for any neclieotide in any position, in a position one avg each base occured around 25% times.
-- Roughly 50% sequences has around 7% GC contents, (45% for BHI)
-- 8 out 12(6 BHI+ 6 Serum) samples contains around adapter contains for around 40% sequences 

Tnseq:
- Median base length: 51bp, phred quality> Q30
- Per Base Sequence Content highly fluctuates except base range 10-20
- No adapter content

2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

- In RNA seq for, more than 5% adapter present, this failed adapter contains test. I've trimmed to filter the adapter content, otherwise it read can get discarded resulting less gene expression count, may misalign with different gene gene count.

### Reads preprocessing
3. How many reads have been discarded after trimming?

- [Trimming Statistics](QC-Summary#trimming-statistics--rna-seq)

4. How can this affect your future analyses and results?

- No significant downstream impact as retain reads > 20M for both medium have well depth

5. How is the quality of your data after trimming?
RNA-Seq
- Adapter content < 5%
- Most reads are 100bp size some are around 60bp

6. What quality threshold did you choose for the leading/trailing/sliding window parameters, and why?
- LEADING:3==TRAILING:3: ,trimmed untill base quality > Q3 (~50% error rate — extremely low quality)
- SLIDINGWINDOW:4:15 to keep more reads than perfect base accuracy balancing rather than being too conservative(6:20) or too aggresive(3:25)
- MINLEN:36 standard, > aligners use seed regions of ~20–30bp as read shorter than the seed length cannot be placed uniquely
- higher length i.e. 50 or > only keep reads that can align confidently

### Genome and Metagenome Assembly
7. What information can you get from the plots and reports given by the assembler (if you get any)?

- Histogram of raw reads: skewed to left, high frequency of short reads with length range 1000-1554
- Histogram of corrected reads: normally distributed i.e. most reads lies around avg length range 7287-7705
- Histogram of corrected-trimmed reads: normally distributed with most reads lies around 7401-7800 length range
- Kmer size: 22 (selected automatically by canu based on sequencing technology, error rate, genome size)
- Kmer frequency histogram for correctd-trimmed: highest in range 30-37-> meaning 30 to 37 number of k-mers apeared in 502752 number of reads

-- Found 835324 overlaps for 11659 reads; 89177 reads have no overlaps.
--   contigs:      9 sequences, total length 3104245 bp (including 0 repeats of total length 0 bp).
--   bubbles:      1 sequences, total length 15021 bp.
--   unassembled:  48 sequences, total length 234696 bp.

8. What intermediate steps generate informative output about the assembly?

raw:
--   Found 100836 reads.
--   Found 533813323 bases (190.64 times coverage).

after correction:
--   Found 11706 reads.
--   Found 99959239 bases (35.69 times coverage).

after trmming:
--   Found 11659 reads.
--   Found 95118747 bases (33.97 times coverage).

9. How many contigs do you expect? How many do you obtain?

Expected 7, but got 9

10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what  differences do you see in the result and why do you think that is?
- It is expected that for same data different assembler produce different result as different assemblers have different algorithm, different intermediate data structure.

- [Canu vs Flye assembly comparision](canu_vs_flye#Assembly Comparison: Canu vs Flye)

11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

A k-mer is every possible substring of length k in the reads.
Small k-mer:
Benefits

- More k-mers per read, better coverage depth
- Tolerant of sequencing errors (less likely a single error destroys a unique match)
- Lower memory usage
- Better sensitivity for finding overlaps

Problems

- Short k-mers appear by chance in many places → high collision rate
- Can't distinguish repetitive regions — a 15-mer might match thousands of genome locations
- Assemblies become fragmented and tangled at repeats

Large K-mers:
Benefits
- Resolves repeats better → longer, more contiguous assemblies


Problems

- A single sequencing error anywhere in the k-mer destroys it entirely
- Misses overlaps in low-coverage regions
- Much higher memory usage

12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

- A read is corrected when Canu finds enough other reads overlapping it to build a consensus and fix errors
- Canu needs a minimum number of overlapping reads at every position to confidently correct. If a region has enough support it gets corrected.
- A read is rescued when it doesn't have enough overlapping reads to be properly corrected — but it is long enough to be worth keeping anyway


### Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have
caused the differences?

From the paper:
used celera assembler which uses overlap layout concensus
This resulted in a closed chromosomal sequence of 2,765,010 nt and 6 complete plasmids sequences, with sizes ranging between 9.3 kbp and 223.7 kbp
Paper got 15 contings

Largest contig:
Paper assembly:   2,765,010 bp  (chromosome)
My assembly: 2,762,475 bp  (tig00000001)
Difference:      2,535 bp  (0.09%)

From my analysis:
tig00000001     2762475 
tig00000002     199382  
tig00000003     22772   
tig00000004     14734   
tig00000005     40013   
tig00000006     15013   
tig00000007     16044   
tig00000008     15428   
tig00000009     24948   
tig00000012     4225

199.3kb to 4.2kb contigs could be plasmids
I got 10 contigs

why I got less contigs:
Canu is good at resolving repeat.
Canu searches specifically for reads long enough to span across the full repeat and uses those bridging reads to confidently join the two sides — Celera simply broke the contig whenever it encountered ambiguity it couldn't resolve.

14. Do you think your assembly is better/worse than the public one?

In terms of number of contigs:
My assembly is better than public.
However in term largest contig size, my assembly is almost similar to the public one.

### Annotation
15. What types of features are detected by the software? Would you trust the prediction
of some features over others and why?

CDS: 3093
tRNA: 70
tmRNA: 1

tRNA matches both structure and sequence, tmRNA only one per bacteria
cds: some does not found in database, hypothetical protein, only predicted based on ORF, less reliable

16. How can you evaluate the quality of the obtained functional annotation?

- By checking if essentials features are presents or not.
- Rate of ‘hypothetical protein’ higher is not good.

17. How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

CDS: 3093
tRNA: 70
tmRNA: 1

18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

1361 out of 3093 ~ 44%

Which is not good.

Then found in the log:
> Not using genus-specific database.

Fix the database then:
Total CDS:       3093
Named:           2374
Hypothetical:    719 (23.2%)

### Mapping
19. What percentage of your reads map back to your contigs? Why do you think that is?

BHI:
ERR1797972_flagstat.txt:39114137 + 0 mapped (98.66% : N/A)
ERR1797973_flagstat.txt:36406428 + 0 mapped (98.69% : N/A)
ERR1797974_flagstat.txt:34269474 + 0 mapped (98.68% : N/A)

Serum:
ERR1797969_flagstat.txt:37463053 + 0 mapped (98.30% : N/A)
ERR1797970_flagstat.txt:39652058 + 0 mapped (98.37% : N/A)
ERR1797971_flagstat.txt:39621879 + 0 mapped (98.34% : N/A)

Most reads found their place in assembly but few reads dont which may be
- Reads from assembly gaps
- Reads from unassembled sequences
- Highly repetitive reads
- Sequencing errors

20. What do you interpret from your read coverage differences across the genome?

High coverage region correspond to highly expressed genes, low coverage regions are lowly expressed and zero coverage regions reveal either assembly gaps or genes completely inactive under the conditions.


21. Do you see big differences between replicates?

### Serum
| ERR1797969 | ERR1797970 | ERR1797971 |
|---|---|---|
| ![](genome_coverage_histogram69) | ![](genome_coverage_histogram70) | ![](genome_coverage_histogram71) |

### BHI
| ERR1797972 | ERR1797973 | ERR1797974 |
|---|---|---|
| ![](genome_coverage_histogram72) | ![](genome_coverage_histogram73) | ![](genome_coverage_histogram74) |


### Read counting
22. What is the distribution of the counts per gene (plot a histogram of read counts per
gene)? Are most genes expressed? How many counts would indicate that a gene is
expressed?

Most genes are not expressed

![](ERR1797969_count_histogram.png)

How many counts would indicate that a gene is expressed?
Count per million: 1 count per million reads, for example,
Gene with 50 counts in a 25M read library:
CPM = (50 / 25,000,000) × 1,000,000 = 2 CPM, so we consider it expressed

### Expression analyses
23. If your expression results differ from those in the published article, why could it be?

My result:
Genes loaded: 3093 
Samples loaded: 6 
Genes after filtering: 2913 
Total DE genes (padj < 0.05): 2296 
Upregulated in Serum (padj < 0.05, log2FC > 1): 631 
Downregulated in Serum (padj < 0.05, log2FC < -1): 612 
1243 genes expressed differently


Paper:
860 genes exhibited significantly
with q < 0.001 and a fold change in expression of >2 (equivalent to log2FC > 1) or <0.5 (equivalent to log2FC < -1)

So we used same threshold but different statistical significance.

Left out genes:
2296 - 1243 = 1053 genes

These genes:
- They are statistically significant but less less than 2× fold change

So the difference is due to statistical significance difference.

With: pajd< 0.001

Total DE genes (padj < 0.001): 2019 
Upregulated in Serum (padj < 0.001, log2FC > 1): 611 
Downregulated in Serum (padj < 0.001, log2FC < -1): 583
1194 genes differentially expressed

Could be due to:
- different assembly
- different annotation
- different mapping

24. How do the different samples and replicates cluster together?

![](2026-05-15_17-30.png)

- PC2 0%, variance within a medium is not important
- PC1, 100%, variance accross the the mediums are very important
- samples clustered clearly seperately indicating strong different between two mediums

25. How did you sort your differential expression results? Why?

> res <- res[order(res$padj), ]
- Sorted all genes from most significant to least significant so I can easily find the genes with the strongest statistical evidence

26. Do you need a normalization step? What would you normalize against? Does DESeq do it?

- Normalization was needed due to different sequencing depth i.e. 
Serum_3     26,016,619
BHI_3       22,118,508
So for I could get  more count for a gene X in serum than to BHI due to the fact that serium has more reads than BHI.

Count normalization was done against the average expression (geometric mean) of every gene across your entire experiment.

For example:
Count:
Gene              BHI_1   BHI_2   BHI_3   Ser_1   Ser_2   Ser_3
IBPFAHIO_00006    1438    1320    1290    2100    2050    2200
IBPFAHIO_00009    1045     980    1010     890     920     870
IBPFAHIO_00013    8707    8200    8500    4100    4300    4050

Geometric mean:
IBPFAHIO_00006: (1438 × 1320 × 1290 × 2100 × 2050 × 2200)^(1/6) = 1724
IBPFAHIO_00009: (1045 × 980 × 1010 × 890 × 920 × 870)^(1/6) = 952
IBPFAHIO_00013: (8707 × 8200 × 8500 × 4100 × 4300 × 4050)^(1/6) = 6044

Gene               BHI_1        BHI_2        BHI_3        Ser_1        Ser_2        Ser_3
IBPFAHIO_00006:  1438/1724    1320/1724    1290/1724    2100/1724    2050/1724    2200/1724
                 = 0.83       = 0.77       = 0.75       = 1.22       = 1.19       = 1.28

IBPFAHIO_00009:  1045/952     980/952      1010/952     890/952      920/952      870/952
                 = 1.10       = 1.03       = 1.06       = 0.93       = 0.97       = 0.91

IBPFAHIO_00013:  8707/6044    8200/6044    8500/6044    4100/6044    4300/6044    4050/6044
                 = 1.44       = 1.36       = 1.41       = 0.68       = 0.71       = 0.67

BHI_1 ratios:   0.83,  1.10,  1.44  → median = 1.10
BHI_2 ratios:   0.77,  1.03,  1.36  → median = 1.03
BHI_3 ratios:   0.75,  1.06,  1.41  → median = 1.06
Ser_1 ratios:   1.22,  0.93,  0.68  → median = 0.93
Ser_2 ratios:   1.19,  0.97,  0.71  → median = 0.97
Ser_3 ratios:   1.28,  0.91,  0.67  → median = 0.91

Gene               BHI_1         BHI_2         BHI_3         Ser_1         Ser_2         Ser_3
IBPFAHIO_00006:  1438/1.10     1320/1.03     1290/1.06     2100/0.93     2050/0.97     2200/0.91
                 = 1307        = 1282        = 1217        = 2258        = 2113        = 2418

IBPFAHIO_00009:  1045/1.10      980/1.03     1010/1.06      890/0.93      920/0.97      870/0.91
                 = 950          = 951        = 953          = 957         = 948         = 956

IBPFAHIO_00013:  8707/1.10     8200/1.03     8500/1.06     4100/0.93     4300/0.97     4050/0.91
                 = 7915        = 7961        = 8019        = 4409        = 4433        = 4451

>norm_counts <- counts(dds, normalized = TRUE)
DESeq did it.

27. What would you do to increase the statistical power of your expression analysis?
Low power = miss real DE genes (false negatives) in words "gene is truly different but we couldn't detect it"
High power = detect real DE genes confidently in "gene is truly different and we found it"

- more data -> more replicates
- higher sequencing depth -> more reads per sample
- smart filter using expression knowledge: instead of setting hard coded filtering threshold for all genes, we can use already known knowledge to retain genes that are consistently expressed.

--------------


#### 1. Genome assembly with Nanopore and Illumina reads
1. Which assembly is more suitable for downstream analyses? Why?
Illumina+Nanopore:
contigs                    16
Largest contig               840748    
Total length                 3134737 
Reference length             3168410   
N50                          488217
misassemblies              4         
misassembled contigs       2         
Misassembled contigs length  109519    

Pacbio:
contigs                    10      
Largest contig               2762475     
Total length                 3115034     
Reference length             3168410    
N50                          2762475     
misassemblies              6           
misassembled contigs       4           
Misassembled contigs length  269557       

Pacbio is better as more continuous, for gene expression if RNASeq reads needs continuous genes otherwise it is dropped resulting lose of expression count.

2. What is the size of the largest contig of each assembly?

Illumina+Nanopore:
Largest contig               840748  
Pacbio:
Largest contig               2762475    

3. Which assembly do you think is more accurate?

Illumina+Nanopore is more accurate
PacBio:            6 misassemblies, 269,557 bp wrong
Illumina+Nanopore: 4 misassemblies, 109,519 bp wrong


4. Compare total assembly length to known/expected genome size.
Illumina+Nanopore: 
Total length                 3134737 
Reference length             3168410   

Pacbio: 
Total length                 3115034     
Reference length             3168410    

#### 2. Assembly evaluation extra methods (BUSCO and Mummerplot/ACT) (note that
for Mummerplot/ACT you need to use the one you didn’t use for the basic analysis)
1. Which BUSCO dataset did you use in your analysis and why?

lactobacillales_odb10 because Enterococcus belongs to the order Lactobacillales.

2. Identify one BUSCO gene marked as “Fragmented”. Why do you think it was
marked as fragmented?

9284at186826    Fragmented      tig00000001     1416849 1416013 -       442.9   246     https://v10-1.orthodb.org/?query=9284at186826   tRNA modification GTPase MnmE
25560at186826   Fragmented      tig00000001     838195  837452  -       209.0   171     https://v10-1.orthodb.org/?query=25560at186826  Glycosyl transferase, family 1
46291at186826   Fragmented      tig00000001     246553  246756  +       55.7    50      https://v10-1.orthodb.org/?query=46291at186826  SAM-dependent methyltransferase
52116at186826   Fragmented      tig00000001     247504  248370  +       180.0   137     https://v10-1.orthodb.org/?query=52116at186826  GTP cyclohydrolase 1 type 2/Nif3
56854at186826   Fragmented      tig00000001     821421  821161  -       71.6    58      https://v10-1.orthodb.org/?query=56854at186826  Ribosomal silencing factor RsfS

it could be due to:
- partial match on one contig, partial in another contig
- gene may be truncated during assembly again partial match
- Sequencing error inside the gene

3. Identify one BUSCO gene marked as “Multi-copy.” How many copies are
present, and what is the function of this gene?

22410at186826  tig00000001  2324799  2325818  glycerol-3-phosphate
22410at186826  tig00000001  2549029  2550054  glycerol-3-phosphate
44746at186826  tig00000001  1063228  1064238  peptidylprolyl
44746at186826  tig00000001  1958525  1959436  peptidylprolyl
61889at186826  tig00000001  664731   664204   Dihydrofolate
61889at186826  tig00000001  78246    78764    Dihydrofolate
6253at186826   tig00000001  1461068  1459503  GMP
6253at186826   tig00000002  76096    74483    GMP


4. How did you filter the alignments for your synteny plot?

- Alignments were filtered using delta-filter with
the -r and -q flags, which retain only the single
best alignment for each position in both the
reference and query genomes respectively.

5. What type of rearrangements can you see in your synteny plot?


![](E745_vs_ref_dotplot_layout.png)

One translocation observed.

#### 3. Annotation refinement
1. Pick one protein annotated by EggNOG and further investigate its predicted function. Use the available information such as the orthologous group (OG) assignment, associated KEGG pathways and KEGG reactions to better understand its possible biological role. Pick a few of the IDs, explain what they represent and if they contribute in some way to the functional classification of the protein.

> IBPFAHIO_00440  1104325.M7W_1864        1.14e-168       471.0   COG0284@1|root,COG0284@2|Bacteria,1TPPH@1239|Firmicutes,4HAJ2@91061|Bacilli,4AZ63@81852|Enterococcaceae 1239|Firmicutes F       Catalyzes the decarboxylation of orotidine 5'- monophosphate (OMP) to uridine 5'-monophosphate (UMP)     pyrF    GO:0003674,GO:0003824,GO:0004590,GO:0005488,GO:0005515,GO:0005575,GO:0005622,GO:0005623,GO:0005737,GO:0005829,GO:0006139,GO:0006206,GO:0006207,GO:0006220,GO:0006221,GO:0006725,GO:0006753,GO:0006793,GO:0006796,GO:0006807,GO:0008150,GO:0008152,GO:0009058,GO:0009112,GO:0009117,GO:0009165,GO:0009218,GO:0009220,GO:0009259,GO:0009260,GO:0009987,GO:0016829,GO:0016830,GO:0016831,GO:0018130,GO:0019438,GO:0019637,GO:0019693,GO:0019856,GO:0034641,GO:0034654,GO:0042802,GO:0044237,GO:0044238,GO:0044249,GO:0044271,GO:0044281,GO:0044424,GO:0044444,GO:0044464,GO:0046112,GO:0046390,GO:0046483,GO:0055086,GO:0071704,GO:0072527,GO:0072528,GO:0090407,GO:1901135,GO:1901137,GO:1901293,GO:1901360,GO:1901362,GO:1901564,GO:1901566,GO:1901576        4.1.1.23        ko:K01591       ko00240,ko01100,map00240,map01100       M00051  R00965  RC00409 ko00000,ko00001,ko00002,ko01000  --       -       OMPdecase

- Gene name: pyrF
- COG category F = Nucleotide transport and metabolism, this gene is involved in making/processing nucleotides.
- GO:0004590  → orotidine-5'-phosphate decarboxylase activity (molecular function)
- GO:0006221  → pyrimidine nucleotide biosynthesis (biological process)
- GO:0005737  → cytoplasm (cellular component)
- ko00240   → Pyrimidine metabolism (KEGG pathway)
- ko01100   → Metabolic pathways (global map)

https://www.kegg.jp/entry/K01591

Gene IBPFAHIO_00440 encodes pyrF, an OMP decarboxylase. It catalyses one step in pyrimidine biosynthesis (making UMP from OMP), which is essential for producing RNA and DNA nucleotides. It is a highly conserved, ancient gene found across all bacteria, classified under COG category F (nucleotide metabolism) and KEGG pathway ko00240 (pyrimidine metabolism).

2. The strain of E. faecium that is studied in this paper is predicted to be
resistant to vancomycin. How many of the genes that belong to the operon
that confers resistance to vancomycin can be found in the annotation
provided by eggnog? If you could not find all of them, which other resources
could you use to do it?

https://www.kegg.jp/entry/map01502https://www.kegg.jp/entry/map01502

LocusTag        GeneName        Description     COG
IBPFAHIO_01407  vanR  Transcriptional  regulatory  protein,  C                  terminal  K
IBPFAHIO_01447  vanZ  VanZ             like        family    V                            
IBPFAHIO_03019  vanS  His              Kinase      A         (phosphoacceptor)  domain    T
IBPFAHIO_03024  vanZ  VanZ             like        family    V                            
IBPFAHIO_03059  vanS  His              Kinase      A         (phosphoacceptor)  domain    T

- Eggnog is general purpose databas, We can use other specialized resistent gene database

3. Use KEGG Mapper to evaluate the completeness of relevant metabolic
pathways, focus on one that seems to be partially incomplete (missing one or
a few genes) and see if the gene/genes missing can be found by other
methods (blast…). Do you think the pathway could still be functional? Has this
absence been reported in closely related strains or species?

![](map01502_20260517_004047.png)

Blast match for gene vanH:
sco:SCO3594     IBPFAHIO_03060  61.392  316     1.18e-146       413

IBPFAHIO_03060  1461580.CCAS010000079_gene4234  8.08e-189       529.0   COG1052@1|root,COG1052@2|Bacteria,1TSZ6@1239|Firmicutes,4HH0S@91061|Bacilli,1ZHDC@1386|Bacillus     1239|Firmicutes CH      D-isomer specific 2-hydroxyacid dehydrogenase, NAD binding domain       ldhA    -       1.1.1.28   ko:K03778,ko:K18347      ko00620,ko01120,ko01502,ko02020,map00620,map01120,map01502,map02020     M00651  R00704  RC00044 ko00000,ko00001,ko00002,ko01000,ko01504     -       -       -       2-Hacid_dh,2-Hacid_dh_C

Quick literature search suggested vanH is an essential gene, pathway is not functional without this gene.

#### 4. Plasmid identification
1. Based on your BLAST results, how many total plasmids did you identify in
your E. faecium (canu) assembly? Assemblers sometimes break a single true
plasmid into multiple smaller contigs. Did you find evidence of a single
plasmid being fragmented across multiple contigs in your assembly? If yes:
Choose one specific case study. State the exact tig numbers involved, and
explain the analyses that you performed to prove these separate contigs
actually belong to the same plasmid. Provide screenshots of your results to
support your explanation.

Found 2 plasmids

tig00000005  gi|1850439835|ref|NZ_AP022823.1|  99.919  40013  Enterococcus
tig00000004  gi|2073829839|ref|NZ_CP079881.1|  95.662  14734  Enterococcus
tig00000008  gi|2073829839|ref|NZ_CP079881.1|  95.847  15428  Enterococcus
tig00000006  gi|2073829839|ref|NZ_CP079881.1|  96.501  15013  Enterococcus


tig00000004  →  NZ_CP079881.1  
tig00000006  →  NZ_CP079881.1  
tig00000008  →  NZ_CP079881.1  

These are fragmented plasmid.

![fractional plasmid screenshot](plasmid_fraction.png)

2. Based on your (canu) assembly output, which specific contigs did you identify
as circular plasmids? Please list their exact tig numbers and provide a
screenshot of your terminal showing the circularity evidence.

![circular contig](circular_contig.png)

3. Select one of the circular contigs that you identified as a plasmid in Q2a. Run
a BLAST search against Enterococcus faecium using the sequence from that
specific contig. In your top 10 hits, is the E745 strain present? Provide a
screenshot of your BLAST results showing the top hits and clearly state which
tig number you chose to search.

tig00000008

![](plasmid_blast_ncbi.png)

4. Looking at the E745 strain hit from the BLAST search you just performed,
what is the exact Accession Number and the Percentage Identity? Provide a
screenshot that displays both of these values for your specific hit.

Percent Identity:	99.75%
Accession number:	CP014532.1

#### 5. SNP calling
1. Explain the structure of a VCF file.



- three section:
(a) at the top header lines contains information about the variant calling, all starts with ##
(b) column header:
#CHROM  POS  ID  REF  ALT  QUAL  FILTER  INFO  FORMAT  SAMPLE
(c) data
> tig00000001     1146    .       AGG     AGGG    146.258 PASS    INDEL;IDV=10;IMF=0.833333;DP=12;VDB=6.21196e-05;SGB=-0.676189;RPBZ=-2.1559;MQBZ=0;BQBZ=-2.28114;SCBZ=-1.4863;MQ0F=0;AC=2;AN=2;DP4=1,0,11,0;MQ=40       GT:PL:DP:SP:AD  1/1:173,20,0:12:0:1,11

Key Columns:

CHROM - Which contig the SNP is on
POS- Position on that contig
ID - SNP ID (. = no name)
REF- Reference base at this position
ALT- Alternative base in sample
QUAL- Quality score of the call
FILTER- Did it pass filters

2. How did you filter the VCF table?

> QUAL>30 && FORMAT/DP>10 && INFO/MQ>30

The variants with phred quality score over 30, depth more than 10 reads and mapping quality over 30(99.9% confidencce) were kept.

3. Which substitution type is the most common in your dataset?
![](tctv.png)

- Transition is most common

4. What is the transition/transversion ratio of your dataset?
Ti/Tv ratio:        1.27


5. What does the SNP distribution look like across the reference genome? Do some regions have more SNPs than others? Why do you think that is?

![](snp_unified.png)

It shows the core chromosome is highly conserved while the genome carried on plasmids accumulates variation rapidly.

#### 6. Evaluating antibiotic resistance potential
1. How many antibiotics is the strain predicted to be resistant to? And sensitive?

# Antimicrobial Class   WGS-predicted phenotype Match   Genetic background
erythromycin    macrolide       Resistant       2       msr(C) (msr(C)_AY004350)
ciprofloxacin   quinolone       Resistant       3
tetracycline    tetracycline    No resistance   0
gentamicin      aminoglycoside  Resistant       2       aac(6')-Ii (aac(6')-Ii_L12710)
linezolid       oxazolidinone   No resistance   0
teicoplanin     glycopeptide    Resistant       3       VanHAX (VanHAX_M97297)
vancomycin      glycopeptide    Resistant       3       VanHAX (VanHAX_M97297)
ampicillin      beta-lactam     Resistant       3
quinupristin+dalfopristin       streptogramin a No resistance   0
fosfomycin      fosfomycin      No resistance   0
chloramphenicol amphenicol      No resistance   0
tigecycline     tetracycline    No resistance   0

6 Resistant
0 Sensitive
6 No resistance

2. Which mutation in the gene gyrA confers resistance to nalidixic acid and ciprofloxacin? And in the gene parC?

Mutation        Nucleotide change       Amino acid change       Resistance      PMID
gyrA p.E87G     GAG -> GGG      E -> G  Nalidixic Acid, Ciprofloxacin   12373497
parC p.S80I     AGC -> ATC      S -> I  Nalidixic Acid, Ciprofloxacin   12373497

> PointFinder identified two point mutations conferring quinolone resistance in E745. In gyrA, a single nucleotide change (GAG→GGG) at codon 87 results in a Glutamic acid to Glycine substitution (p.E87G), disrupting the quinolone binding pocket of DNA gyrase. In parC, a nucleotide change (AGC→ATC) at codon 80 results in a Serine to Isoleucine substitution (p.S80I), altering the fluoroquinolone binding site of topoisomerase IV. Together these mutations confer high-level resistance to both nalidixic acid and ciprofloxacin, consistent with the Resistant phenotype predicted by ResFinder (PMID: 12373497).

3. Which mapping method uses ResFinder?
ResFinder usage blast under the hood.

4. Why is it important to evaluate the antibiotic resistance potential of a bacterial strain?

> Knowing which antibiotics work guides doctors to prescribe the right treatment and avoid ineffective drugs.
Identifying a resistant strain like E745 allows hospitals to isolate patients quickly and prevent the infection spreading to others.
Resistance genes can transfer between bacteria, so tracking them helps public health authorities monitor and contain outbreaks.
Understanding resistance mechanisms at the molecular level helps researchers develop new antibiotics that can bypass or overcome existing resistance.


#### 7. Identify essential genes for growth in human serum based on the Tn-Seq data analysis.
1. How did the authors get the data from the Tn-Seq analysis? What type of data is it?

- The researchers created thousands of bacterial mutants, each with a transposon randomly inserted into a different gene, essentially "knocking out" one gene per mutant.
- They grew this mixed pool of mutants in either normal growth medium (BHI) or human serum, then extracted all the DNA.
- They sequenced the DNA (not the whole DNA, rather small around Tnseq) to count how many of each mutant survived in each condition.


2. What is the goal of the Tn-Seq analysis?
To identify the essential genes for surviving. If a mutant became rare or disappeared in serum, it meant that gene was important for surviving in serum. If it thrived, that gene was actually holding the bacteria back.

3. Which genes seem to be important for E. faecium to grow in human serum? Attach a plot that supports your conclusion, analyze it and explain briefly your workflow.



#### 8. Polishing the assembly with Illumina reads.
1. What types of corrections were made?
Insertion and deletion
2. How many corrections of each type were made?
3 insertion
263 deletion
3. How did the quality of your genome change after polishing? (run QUAST to find out)
Before polishing:
  Contigs: 10
  Total bases: 3115034
After polishing:
  Contigs: 10
  Total bases: 3115191
Almost same as original assembly

4. Why do we typically use Illumina reads for polishing?
Because of high accuracy.

5. What does the polishing result tell you about the quality of your original assembly?
The original assembly with pacbio was very close to good quality.