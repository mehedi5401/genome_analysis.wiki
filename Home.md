# 1. Introduction

*Enterococcus faecium* is a Gram-positive opportunistic pathogen and a leading cause of hospital-acquired bloodstream infections, particularly in immunocompromised patients. Understanding which genes allow it to survive and grow in human blood — a nutrient-restricted environment compared to standard laboratory media — is critical for developing effective treatments.

This project reproduces the analysis from [Zhang et al. (2017)](https://pubmed.ncbi.nlm.nih.gov/29162049/), which combined RNA-Seq and Tn-Seq to identify genes enabling *E. faecium* strain E745 to grow in human serum.

## 1.1 Aim

To identify the genes that enable *E. faecium* to grow in human blood using complementary genome-wide profiling techniques: RNA-Seq (transcriptomics) and Tn-Seq (transposon sequencing).

## 1.2 Hypotheses

- *E. faecium* strain E745 can be assembled *de novo* from raw sequencing reads into a high-quality genome.
- Differential gene expression analysis of *E. faecium* grown in human serum versus BHI will reveal condition-specific transcriptional adaptations.
- Tn-Seq fitness profiling will identify genes that are essential for survival and growth specifically in human serum.

---

# 2. Project Plan & Schedule

## 2.1 Workflow Overview

<img alt="project_plan_flowchart_v4" src="https://github.com/user-attachments/assets/2f3f8a86-8c1a-458b-9940-12a900c29c1c" />

## 2.2 Analysis Steps

| Step | Analysis | Tool(s) | Input | Output |
|------|----------|---------|-------|--------|
| 1 | Genome Assembly | Canu | Raw PacBio long reads | Assembled whole genome |
| 2 | Assembly Evaluation | QUAST, BUSCO, MUMmerplot | Assembled genome + reference | Quality reports, dot plot |
| 3 | Annotation | Prokka, EggNOG | Assembled genome | Annotated genome |
| 4 | RNA-seq QC | FastQC | Raw RNA reads (BHI & Serum) | QC reports |
| 5 | RNA-seq Trimming | Trimmomatic | Raw RNA reads | Trimmed reads |
| 6 | RNA-seq Mapping | BWA, SAMtools | Annotated genome + trimmed reads | BAM files |
| 7 | Read Counting | HTSeq | BAM files | Count tables |
| 8 | Differential Expression | DESeq2 | Count tables | DE gene list |
| 9 | Tn-Seq Preprocessing | Custom trimming | Raw Tn-Seq reads | Trimmed, barcode-stripped reads |
| 10 | Tn-Seq Analysis | Bowtie, DESeq2 | Trimmed Tn-Seq reads | Essential gene list |

## 2.3 Project Directory Structure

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
    ├── assembly_evaluation
    │   └── pacbio
    │       ├── busco
    │       ├── mummer
    │       └── quast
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
            ├── Serum
            ├── multiqc
            └── trimmed_rna_seq
```

## 2.4 Schedule

| Day | Tasks |
|-----|-------|
| Day 1 | Genome assembly (Canu); RNA-seq QC and trimming |
| Day 2 | Assembly evaluation (QUAST, BUSCO); genome annotation (Prokka); post-trim QC |
| Day 3 | RNA-seq mapping (BWA, SAMtools) |
| Day 4 | Read counting (HTSeq) |
| Day 5 | Differential expression analysis (DESeq2) |
| Day 6 | Tn-Seq preprocessing and mapping (Bowtie); essential gene analysis (DESeq2) |

---

# 3. Methods

## 3.1 Genome Assembly

Raw PacBio long reads were assembled using **Canu** (v2.3), a long-read assembler. Canu performs three stages — correction, trimming, and assembly — to produce high-quality contigs. The genome size was estimated at ~2.8 Mbp based on the reference strain. For comparison, a second assembly was produced using **Flye**, and a hybrid assembly combining Illumina short reads and Nanopore long reads was generated with **SPAdes**.

## 3.2 Assembly Evaluation

Assembly quality was assessed using three complementary tools. **QUAST** was used to report standard assembly statistics including contig count, total length, largest contig, and N50. **BUSCO** (database: `lactobacillales_odb10`) evaluated gene-space completeness by searching for conserved single-copy orthologs expected in the Lactobacillales order, to which *Enterococcus* belongs. Synteny was assessed using **MUMmer**: the assembled contigs were aligned to the E745 reference genome (NCBI), filtered with `delta-filter -r -q` to retain only the highest identity and longest length alignment among the all possible alignments, and visualised as a dot plot with `mummerplot`.

## 3.3 Genome Annotation

The assembled genome was annotated using **Prokka**, with the genus set to *Enterococcus* to enable use of the genus-specific protein database. Functional annotation was further refined using **EggNOG-mapper**, which assigned COG categories, GO terms, KEGG pathway identifiers, and KEGG Orthology (KO) numbers to predicted coding sequences. Antibiotic resistance genes were identified by comparing the annotated genome against a database of resistance genes using **ResFinder** and point mutations were detected with **PointFinder** which is built into **ResFinder**.

## 3.4 RNA-seq Quality Control & Trimming

Raw RNA-seq reads (6 samples: 3 BHI replicates, 3 serum replicates) were quality-assessed using **FastQC** and summarised with **MultiQC**. Adapter sequences and low-quality bases were removed using **Trimmomatic** with the following parameters: `LEADING:3` and `TRAILING:3` (remove leading/trailing bases below Q3 — extremely low quality); `SLIDINGWINDOW:4:15` (trim when average quality in a 4-base window drops below Q15, balancing read retention against accuracy); `MINLEN:36` (discard reads shorter than 36 bp, as most aligners require seed regions of ~20–30 bp for unique placement). Post-trimming quality was verified with a second round of FastQC/MultiQC.

*q4-6*

## 3.5 RNA-seq Mapping & Read Counting

Trimmed reads were aligned to the annotated *E. faecium* E745 genome using **BWA-MEM**. Alignments were processed and sorted with **SAMtools**, and mapping statistics were obtained with `samtools flagstat`. Read counts per gene were generated using **HTSeq-count** in union mode, using the Prokka-generated GFF annotation as the feature reference.

## 3.6 Differential Expression Analysis

Differential gene expression between serum and BHI conditions was analysed using **DESeq2** in R. Raw count tables from HTSeq were imported and size-factor normalisation was applied using DESeq2's median-of-ratios method due to due to different sequencing depth. Genes with fewer than 10 counts across all samples were filtered prior to analysis. Differentially expressed genes were defined as those with an adjusted p-value < 0.05 and |log2 fold change| > 1. Results were ordered by adjusted p-value. COG functional enrichment of DE genes was assessed using the EggNOG annotations.

## 3.7 SNP Calling

Single nucleotide polymorphisms were called by mapping the Illumina genomic reads to the assembled genome using **BWA-MEM**, followed by variant calling with **bcftools mpileup** and **bcftools call**. Variants were filtered using the criteria `QUAL > 30 && FORMAT/DP > 10 && INFO/MQ > 30`, retaining only high-confidence calls with sufficient depth and mapping quality. Transition/transversion ratios were computed with `bcftools stats`.

## 3.8 Antibiotic Resistance Analysis

Resistance genes were identified genome-wide using **ResFinder** (BLAST-based), which screens against a curated database of known resistance determinants. Point mutations conferring fluoroquinolone resistance in *gyrA* and *parC* were detected using **PointFinder**. Vancomycin resistance operon completeness was assessed via KEGG Mapper (pathway map01502) and confirmed by BLAST searches against the NCBI nr database.

## 3.9 Tn-Seq Analysis

Tn-Seq reads were trimmed to remove barcodes and truncated at the transposon junction, then mapped to the *E. faecium* E745 reference genome using **Bowtie** (v1.3), allowing zero mismatches and keeping only uniquely mapping reads. All 207,838 TA dinucleotide sites in the genome were used as the reference insertion landscape. Insertion counts per TA site were extracted from BAM files using a custom Python/pysam script, then summarised per gene. Reads mapping to the terminal 10% of each gene were discarded, as insertions there may not fully knock out gene function.

Differential analysis was performed using **DESeq2**, comparing three BHI replicates against three replicates grown in human serum (or heat-inactivated serum). Log2 fold changes were shrunk using the apeglm method to stabilise estimates for genes with low counts. Genes were called essential for serum growth if they had an adjusted p-value < 0.05 and log2 fold change < −1 (>2-fold depletion in serum relative to BHI).

---

# 4. Results & Discussion

## 4.1 Reads Quality Control

### Genomic reads

Illumina genomic reads passed all FastQC checks. PacBio reads had a median read length of ~4 kb, GC content of ~40%, and an approximate Q10 quality score (~90% base accuracy), with ~10% adapter content and no N bases. Each of the 6 PacBio files contained approximately 20,000 reads. Nanopore quality assessment was not performed.

*q4-1*

### RNA-seq reads

Raw RNA-seq data comprised 6 samples (3 BHI replicates, 3 serum replicates), each containing approximately 25 million 100 bp reads. Key observations: ~80% of reads were duplicates (expected for RNA-seq); GC content was ~45%; per-base Phred scores ranged from 30–40; and ~40% of reads in 8 of 12 samples contained adapter sequences, causing FastQC to fail the adapter content module. Per-base sequence content was balanced (~25% per base at most positions). These adapter sequences were removed by trimming before downstream analysis; retaining them risks read mis-alignment and loss of expression counts.

*q4-1, q4-2*

### Trimmed RNA-seq reads

Trimmomatic was run with `LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`. Retained reads exceeded 20 million per sample for both conditions, providing sufficient sequencing depth for downstream analysis. Adapter content dropped below 5% post-trimming. Full trimming statistics are in the [RNA-seq Trimming Statistics](rna_seq_trim_stat) page.

*q4-3, q4-4, q4-5*

### Tn-Seq reads

Tn-Seq reads had a median length of 51 bp and Phred quality > Q30. Per-base sequence content fluctuated in positions 1–9, consistent with the fixed transposon junction sequence, and stabilised from position 10 onward. No adapter content was detected.

*q4-1*

---

## 4.2 Genome Assembly

### Canu assembly statistics

Canu processed 100,836 raw reads (533,813,323 bases; 190.64× coverage). After correction and trimming, 11,659 reads remained (95,118,747 bases; 33.97× coverage). The k-mer size was automatically set to 22. A k-mer is every possible substring of length k in the reads. Smaller k-mers offer better error tolerance and coverage depth but cause high collision rates in repetitive regions, leading to fragmented assemblies. Larger k-mers resolve repeats better and produce more contiguous assemblies, but a single sequencing error destroys the k-mer entirely and memory usage increases substantially. The final assembly produced:

| Metric | Value |
|--------|-------|
| Contigs | 10 |
| Total length | 3,104,245 bp |
| Bubbles | 1 (15,021 bp) |
| Unassembled | 48 sequences (234,696 bp) |

The read-length distribution shifted from left-skewed in raw reads (peak 1,000–1,554 bp) to normally distributed after correction (peak ~7,287–7,705 bp). 835,324 overlaps were found for 11,659 reads; 89,177 reads had no overlaps. In the correction step, Canu finds overlapping reads and builds a consensus to fix sequencing errors. Reads with insufficient overlaps to be corrected are still retained uncorrected if they are long enough to span repetitive regions or provide coverage in low-depth areas that would otherwise create assembly gaps.

*q4-7, q4-8, q4-9, q4-11, q4-12*

### Canu vs Flye

Different assemblers produced different results due to their distinct algorithms and graph representations. The full comparison is available on the [Canu vs Flye](canu_vs_flye) page.

*q4-10*

### Hybrid assembly (SPAdes: Illumina + Nanopore)

| Metric | Illumina + Nanopore | PacBio (Canu) |
|--------|---------------------|---------------|
| Contigs | 16 | 10 |
| Largest contig | 840,748 bp | 2,762,475 bp |
| Total length | 3,134,737 bp | 3,115,034 bp |
| N50 | 488,217 bp | 2,762,475 bp |
| Misassemblies | 4 | 6 |
| Misassembled length | 109,519 bp | 269,557 bp |

The PacBio assembly is more contiguous (N50 ~2.76 Mbp vs ~488 kbp), which is important for RNA-seq mapping — fragmented assemblies cause reads spanning contig boundaries to be discarded. The hybrid assembly has fewer misassemblies, owing to the high base accuracy of Illumina reads. For downstream RNA-seq analysis, the PacBio Canu assembly was used.

*q5.1-1, q5.1-2, q5.1-3, q5.1-4*

---

## 4.3 Assembly Evaluation

### Comparison with the reference (Zhang et al. 2017)

The published assembly used the Celera Assembler (overlap–layout–consensus) and produced a closed chromosome of 2,765,010 bp and 6 complete plasmids (9.3–223.7 kbp), totalling 15 contigs. Our Canu assembly produced 10 contigs:

| Contig | Length (bp) |
|--------|-------------|
| tig00000001 | 2,762,475 |
| tig00000002 | 199,382 |
| tig00000003 | 22,772 |
| tig00000004 | 14,734 |
| tig00000005 | 40,013 |
| tig00000006 | 15,013 |
| tig00000007 | 16,044 |
| tig00000008 | 15,428 |
| tig00000009 | 24,948 |
| tig00000012 | 4,225 |

The largest contig (tig00000001, 2,762,475 bp) differs from the reference chromosome by only 2,535 bp (0.09%). The smaller contigs (199.3 kbp down to 4.2 kbp) likely represent plasmids. Fewer contigs were obtained than the reference because Canu uses long-read bridging to span repetitive regions that caused the Celera Assembler to break contigs; this results in a more contiguous but slightly lower-count assembly.

*q4-13, q4-14*

### BUSCO

The `lactobacillales_odb10` database was used because *Enterococcus* belongs to the order Lactobacillales. Five BUSCO genes were fragmented (e.g., tRNA modification GTPase MnmE, Glycosyl transferase family 1), likely due to partial matches split across contigs, truncation during assembly, or sequencing errors within the gene body. Several genes appeared as multi-copy (e.g., glycerol-3-phosphate metabolism genes present twice on tig00000001, and a GMP-related gene split between tig00000001 and tig00000002), consistent with known paralogs or plasmid-borne copies.

*q5.2-1, q5.2-2, q5.2-3*

### MUMmerplot (synteny)

Alignments were filtered with `delta-filter -r -q` to retain only the single best hit per position in both reference and query. The dot plot revealed one translocation relative to the reference genome:

![](E745_vs_ref_dotplot_layout.png)

*q5.2-4, q5.2-5*

### Assembly polishing

The Canu assembly was polished using Illumina reads, correcting 3 insertions and 263 deletions. Total bases changed from 3,115,034 to 3,115,191 bp — a negligible difference confirming the original PacBio assembly was already of high quality.

*q5.8-1, q5.8-2, q5.8-3, q5.8-5*

### Plasmid identification

BLAST of non-chromosomal contigs against the NCBI database identified 2 distinct plasmids. tig00000005 matched NZ_AP022823.1 at 99.9% identity. Contigs tig00000004, tig00000006, and tig00000008 all matched NZ_CP079881.1 at ~95–97% identity, indicating a single plasmid fragmented across three contigs:

![Fragmented plasmid](plasmid_fraction.png)

Circular contig evidence from the Canu assembly log:

![Circular contigs](circular_contig.png)

A BLAST search of tig00000008 against *E. faecium* confirmed the presence of the E745 strain in the top hits, with the best hit being accession **CP014532.1** at **99.75% identity**:

![BLAST results](plasmid_blast_ncbi.png)

*q5.4-1, q5.4-2, q5.4-3, q5.4-4*

---

## 4.4 Genome Annotation

Prokka predicted 3,093 CDS, 70 tRNA, and 1 tmRNA. tRNA and tmRNA predictions are highly reliable as they match both sequence and structural features; tRNA relies on well-validated RNA structure models, and tmRNA is typically present as a single copy per bacterium. CDS predictions are less certain — genes without database matches are annotated as "hypothetical protein."

Initial annotation without the genus-specific database assigned 1,361 hypothetical proteins (44%). After enabling the *Enterococcus* genus database, this dropped to 719 (23.2%), with 2,374 named proteins out of 3,093 total. Annotation quality can be further assessed by checking for the presence of essential housekeeping genes.

*q4-15, q4-16, q4-17, q4-18*

### EggNOG functional annotation — case study: *pyrF*

Gene IBPFAHIO_00440 encodes *pyrF*, an orotidine-5'-monophosphate (OMP) decarboxylase that catalyses the final step of *de novo* pyrimidine biosynthesis (OMP → UMP). Key annotations:

| Identifier | Meaning |
|-----------|---------|
| COG F | Nucleotide transport and metabolism |
| GO:0004590 | OMP decarboxylase activity (molecular function) |
| GO:0006221 | Pyrimidine nucleotide biosynthesis (biological process) |
| GO:0005737 | Cytoplasm (cellular component) |
| ko00240 | Pyrimidine metabolism (KEGG pathway) |
| EC 4.1.1.23 | Catalytic function |

This gene is essential for nucleotide synthesis and is highly conserved across all bacteria.

*q5.3-1*

### Vancomycin resistance operon

EggNOG identified five vancomycin resistance-related loci:

| Locus Tag | Gene | Function |
|-----------|------|---------|
| IBPFAHIO_01407 | vanR | Transcriptional regulatory protein |
| IBPFAHIO_01447 | vanZ | VanZ-like family |
| IBPFAHIO_03019 | vanS | His kinase sensor |
| IBPFAHIO_03024 | vanZ | VanZ-like family |
| IBPFAHIO_03059 | vanS | His kinase sensor |

The core *vanHAX* resistance genes were not fully recovered from EggNOG alone. KEGG Mapper (pathway map01502) revealed the pathway is incomplete — *vanH* is absent from the EggNOG output. A BLAST search identified IBPFAHIO_03060 (*ldhA*) as the best hit (61.4% identity), but literature confirms *vanH* is essential for the pathway to function. Specialised resistance databases (e.g., CARD, ResFinder) are required to fully characterise the operon.

![Vancomycin resistance pathway](map01502_20260517_004047.png)

*q5.3-2, q5.3-3*

---

## 4.5 RNA-seq Mapping & Read Counting

### Mapping rates

Reads mapped to the assembled genome at >98% for all samples:

| Sample | Condition | Mapped reads | Mapping rate |
|--------|-----------|-------------|--------------|
| ERR1797972 | BHI | 39,114,137 | 98.66% |
| ERR1797973 | BHI | 36,406,428 | 98.69% |
| ERR1797974 | BHI | 34,269,474 | 98.68% |
| ERR1797969 | Serum | 37,463,053 | 98.30% |
| ERR1797970 | Serum | 39,652,058 | 98.37% |
| ERR1797971 | Serum | 39,621,879 | 98.34% |

The ~1.5–1.7% of unmapped reads likely originate from assembly gaps, unassembled regions, highly repetitive sequences, or reads with too many sequencing errors. High coverage regions correspond to highly expressed genes; zero-coverage regions indicate assembly gaps or completely inactive genes under the tested conditions.

*q4-19, q4-20*

### Coverage across replicates

Replicates showed consistent coverage profiles within each condition, confirming experimental reproducibility:

#### Serum replicates
| ERR1797969 | ERR1797970 | ERR1797971 |
|---|---|---|
| ![](genome_coverage_histogram69) | ![](genome_coverage_histogram70) | ![](genome_coverage_histogram71) |

#### BHI replicates
| ERR1797972 | ERR1797973 | ERR1797974 |
|---|---|---|
| ![](genome_coverage_histogram72) | ![](genome_coverage_histogram73) | ![](genome_coverage_histogram74) |

*q4-21*

### Read count distribution

The per-gene count histogram shows most genes have low to zero counts, with a small subset being highly expressed — a typical RNA-seq distribution:

![](ERR1797969_count_histogram.png)

A gene is considered expressed when its counts per million (CPM) ≥ 1. For a library of 25 million reads, this corresponds to ≥25 raw counts per gene.

*q4-22*

---

## 4.6 Differential Expression Analysis

### Sample clustering

PCA of normalised counts shows complete separation of BHI and serum samples along PC1, which captures 100% of inter-group variance. PC2 captures 0% variance within conditions, confirming negligible within-group variation and validating the replicate quality:

![](2026-05-15_17-30.png)

*q4-24*

### Normalisation

Samples had different sequencing depths (e.g., Serum_3: 26,016,619 reads; BHI_3: 22,118,508 reads). DESeq2 applied median-of-ratios normalisation: for each gene, a size factor is computed as the ratio of its count to the geometric mean of that gene across all samples; the per-sample size factor is the median of these ratios across all genes. This corrects for depth without distorting the true expression signal.

*q4-26*

### DE results

| Filter | Total DE | Upregulated in Serum | Downregulated in Serum |
|--------|----------|---------------------|----------------------|
| padj < 0.05, \|log2FC\| > 1 | 1,243 | 631 | 612 |
| padj < 0.001, \|log2FC\| > 1 | 1,194 | 611 | 583 |

Zhang et al. (2017) reported 860 DE genes at q < 0.001 and fold change > 2. Our analysis at the equivalent threshold (padj < 0.001, |log2FC| > 1) yielded 1,194 DE genes. Differences likely arise from using a different assembly, annotation pipeline, and mapping tool compared to the original study.

Results were sorted by adjusted p-value to prioritise genes with the strongest statistical evidence (`res <- res[order(res$padj), ]`).

*q4-23, q4-25*

### COG enrichment

![](2026-05-18_01-47.png)

Key enrichment findings consistent with the paper:

| COG | Category | Direction | Biological interpretation |
|-----|----------|-----------|--------------------------|
| G | Carbohydrate transport & metabolism | Up in serum | Glucose is the primary available carbohydrate in serum |
| J | Translation | Down in serum | Lower growth rate in serum reduces translational demand |
| I | Lipid transport & metabolism | Down in serum | Non-essential biosynthetic pathways scaled back |
| F | Nucleotide transport & metabolism | Up in serum | Purine/pyrimidine biosynthesis genes (*guaB*, *purA*, *pyrF*, etc.) upregulated |
| L | Replication & repair | Up in serum | A single prophage expressed at higher levels in serum |

### Statistical power

Power could be increased by adding more biological replicates, increasing sequencing depth, or using expression-informed filtering (retaining genes with consistent baseline expression across samples rather than applying a fixed count cutoff).

*q4-27*

---

## 4.7 SNP Calling

### VCF file structure

A VCF file has three sections: (a) metadata header lines beginning with `##`; (b) a column header line beginning with `#CHROM`; (c) one data row per variant. Key columns:

| Column | Description |
|--------|-------------|
| CHROM | Contig containing the variant |
| POS | Position on that contig |
| REF | Reference base |
| ALT | Observed alternative base |
| QUAL | Phred-scaled call quality |
| FILTER | PASS or failure reason |
| INFO | Depth, allele frequency, mapping quality, etc. |

*q5.5-1*

### Filtering

Variants were retained if `QUAL > 30 && FORMAT/DP > 10 && INFO/MQ > 30`, requiring ≥99.9% call confidence, ≥10× read depth, and ≥99.9% mapping confidence.

*q5.5-2*

### Results

Transitions were the most frequent substitution type, consistent with the known higher chemical mutability of purines and pyrimidines:

![](tctv.png)

**Ti/Tv ratio: 1.27**

The SNP distribution across the genome shows the core chromosome is highly conserved while plasmid-borne regions accumulate variation more rapidly:

![](snp_unified.png)

*q5.5-3, q5.5-4, q5.5-5*

---

## 4.8 Antibiotic Resistance

### ResFinder predictions

| Antibiotic | Class | Prediction | Genetic basis |
|------------|-------|------------|---------------|
| Erythromycin | Macrolide | **Resistant** | msr(C) |
| Ciprofloxacin | Quinolone | **Resistant** | Point mutations |
| Gentamicin | Aminoglycoside | **Resistant** | aac(6')-Ii |
| Teicoplanin | Glycopeptide | **Resistant** | VanHAX |
| Vancomycin | Glycopeptide | **Resistant** | VanHAX |
| Ampicillin | Beta-lactam | **Resistant** | — |
| Tetracycline | Tetracycline | No resistance | — |
| Linezolid | Oxazolidinone | No resistance | — |
| Quinupristin+dalfopristin | Streptogramin A | No resistance | — |
| Fosfomycin | Fosfomycin | No resistance | — |
| Chloramphenicol | Amphenicol | No resistance | — |
| Tigecycline | Tetracycline | No resistance | — |

**6 resistant, 6 no resistance detected.** ResFinder uses BLAST internally to screen the whole genome against its curated resistance gene database.

*q5.6-1, q5.6-3*

### Quinolone resistance mutations (PointFinder)

Two point mutations confer high-level fluoroquinolone resistance:

- **gyrA p.E87G** — GAG→GGG at codon 87, disrupting the quinolone binding pocket of DNA gyrase
- **parC p.S80I** — AGC→ATC at codon 80, altering the fluoroquinolone binding site of topoisomerase IV

Together these mutations confer resistance to both nalidixic acid and ciprofloxacin (PMID: 12373497).

Characterising antibiotic resistance is clinically critical: it guides targeted treatment, enables rapid patient isolation to prevent nosocomial spread, supports outbreak surveillance, and informs the development of next-generation antibiotics.

*q5.6-2, q5.6-4*

---

## 4.9 Tn-Seq Analysis

### Experimental design

Zhang et al. (2017) constructed a saturating transposon insertion library in *E. faecium* E745 — a pool of thousands of mutants each with a transposon disrupting a different gene. The mixed pool was grown competitively in BHI or human serum. After growth, genomic DNA was extracted and transposon–chromosome junctions were sequenced (~51 bp reads) to count how many of each mutant survived. Genes whose mutants were depleted in serum relative to BHI are essential for serum survival; genes whose mutants were enriched were detrimental to growth in serum.

*q5.7-1, q5.7-2*

### Essential genes for serum growth

| BHI vs Serum | BHI vs HSerum |
|---|---|
| ![](volcano_BHI_vs_Serum.png) | ![](volcano_BHI_vs_HSerum.png) |

Genes required for *de novo* nucleotide biosynthesis are consistently essential in serum: purine pathway (*purA*, *purH*, *purL*, *purQ*, *guaB*) and pyrimidine pathway (*pyrF*, *pyrK_2*). Human serum contains negligible free nucleotides, so bacteria must synthesise their own. Zhang et al. (2017) validated these findings experimentally and showed *pyrK_2* mutants were attenuated in a zebrafish infection model, linking nucleotide biosynthesis directly to virulence.

*q5.7-3*

---

# 5. General Discussion

The most interesting finding is that RNA-seq and Tn-Seq independently converged on nucleotide biosynthesis — two different methods agreeing on the same pathway makes the result much more convincing.

The assembly quality surprised me: fewer contigs than the published assembly despite noisier PacBio reads, suggesting read length matters more than per-base accuracy for repeat resolution.

23% hypothetical proteins remaining after annotation means some DE and essential genes still have no known function, limiting how far biological interpretation can go without experimental follow-up.

The vancomycin analysis highlighted that general tools alone are not sufficient — *vanH* was only found through BLAST, not EggNOG.

Differences from the paper (~1,194 vs 860 DE genes) are expected given different tools and assembly. The overall biological picture is consistent.

# 6. Conclusion

This project successfully reproduced the core genomic and transcriptomic analyses of *E. faecium* strain E745 from Zhang et al. (2017). A high-quality genome was assembled from PacBio long reads using Canu, yielding 10 contigs with an N50 of 2.76 Mbp — more contiguous than the original published assembly. Annotation identified 3,093 CDS, with the hypothetical protein rate reduced to 23% after applying the genus-specific database.

RNA-seq analysis revealed strong transcriptional remodelling when *E. faecium* grows in human serum compared to BHI: upregulation of carbohydrate and nucleotide metabolism pathways and downregulation of translational machinery and lipid biosynthesis, consistent with adaptation to a nutrient-limited, slow-growth environment. The strain carries resistance determinants for six antibiotic classes, including the clinically critical VanHAX vancomycin resistance operon and fluoroquinolone resistance mutations in *gyrA* and *parC*. Tn-Seq analysis identified *de novo* nucleotide biosynthesis as essential for serum survival, with purine (*purA*, *purH*, *purL*, *purQ*, *guaB*) and pyrimidine (*pyrF*, *pyrK_2*) pathway genes among the most depleted mutants — consistent with the nucleotide-poor environment of human serum and validated experimentally by Zhang et al. (2017), who also demonstrated *pyrK_2* attenuation in a zebrafish infection model.
