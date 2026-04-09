
<img width="1020" height="2850" alt="efaecium_flowchart (1)@3x (1)" src="https://github.com/user-attachments/assets/ea5c0aff-1ffb-41b9-afb5-3787792642f0" />

# E. faecium E745 — Analysis Steps
> Zhang et al. 2017 · BMC Genomics · DOI: 10.1186/s12864-017-4299-9

---

## B1 · QC & Trimming · ~1h

| Tool | Description | Input | Output |
|---|---|---|---|
| FastQC + MultiQC | Reads raw sequencing files and generates a quality report. Flags low quality bases, adapter contamination, and high duplication. MultiQC combines all reports into one summary. | `.fastq.gz` raw | `.html` reports |
| Trimmomatic | Removes adapter sequences and low quality bases. Outputs paired reads (both ends survived) and single reads (only one end survived) per sample. | `.fastq.gz` raw | `.fastq.gz` trimmed (paired + single) |
| FastQC + MultiQC (post-trim) | Runs the same quality check on trimmed reads to confirm all problems were resolved before proceeding. | `.fastq.gz` trimmed | `.html` reports |

---

## B2 · Genome Assembly · ⚠ ~17h total · 💾 ~30 GB temp

| Tool | Description | Input | Output |
|---|---|---|---|
| Flye `~5h (16 cores)` | Assembles PacBio and Nanopore long reads into a draft genome. Long reads span repetitive regions that confuse short read assemblers, producing a more complete assembly. | PacBio + Nano `.fastq.gz` | `assembly.fasta` |
| BWA + Pilon `~12h (2 cores)` | Maps accurate Illumina reads back onto the draft genome. Pilon corrects errors introduced by the less accurate long reads. BAM files (~20–30 GB) can be deleted after polishing. | `assembly.fasta` + `.fq.gz` | `assembly_polished.fasta` · [temp] `.bam` |
| RepeatMasker `~1h 40min (4 cores)` | Scans the polished genome for repetitive DNA sequences and masks them, preventing false alignments in downstream mapping. | `assembly_polished.fasta` | `assembly_masked.fasta` |

> 🔄 **Alternatives:** SPAdes (hybrid ~2h) · Canu (long reads only ~2.5h)

---

## B3 · Assembly Evaluation · ~2h · all three run in parallel

| Tool | Description | Input | Output | Expect |
|---|---|---|---|---|
| QUAST `<15 min` | Calculates assembly statistics: number of contigs, total length, largest contig, N50. | `assembly_polished.fasta` | `.html` report | 7 contigs · largest ~2.76 Mbp |
| BUSCO `variable` | Checks completeness by searching for genes expected in all bacteria. Score above 95% means nearly all expected genes were recovered. | `assembly_polished.fasta` | Completeness score | >95% |
| MUMmerplot `<5 min` | Aligns your assembly against a reference E. faecium genome and draws a dot plot showing structural similarity. | Assembly + reference `.fasta` | `.png` dot plot | High synteny |

---

## B4 · Annotation · ⚠ eggNOG ~13h · Prokka <5 min

> ⚡ Start B5A and B5B immediately after Prokka — no need to wait for eggNOGmapper

| Tool | Description | Input | Output |
|---|---|---|---|
| Prokka `<5 min` | Predicts gene locations and assigns functions from bacterial gene databases. Produces the `.gff` file that all downstream mapping depends on. | `assembly_polished.fasta` | `E745.gff` · `E745.faa` · `E745.fasta` |
| eggNOGmapper `~13h (2 cores)` | Maps predicted proteins to biological databases to assign COG categories, KEGG pathways, and GO terms. Needed to interpret which pathways are active in serum. | `E745.faa` | `eggnog_annotations.txt` |
| MOB-suite `~30 min` | Identifies which contigs are plasmids rather than chromosomal DNA. Expects 6 plasmids ranging from 9.3 kbp to 223.7 kbp. | `assembly_polished.fasta` | `plasmid_report.txt` |
| ABRicate `~10 min` | Screens the genome against resistance gene databases to confirm vancomycin and ampicillin resistance genes, validating this is genuinely VRE. | `assembly_polished.fasta` | `resistance_genes.txt` |

---

## B5A · RNA-seq Analysis · ⚠ ~19h · 💾 ~50 GB temp · parallel with B5B

| Tool | Description | Input | Output |
|---|---|---|---|
| BWA index `~5 min` | Builds a searchable index of the genome. A one-time step that makes all subsequent mapping much faster. | `E745.fasta` | Index files |
| BWA + SAMtools `~30 min/sample` | Aligns each RNA-seq read to the genome to find which gene it came from. SAMtools sorts and indexes the alignments. BAM files (~5–8 GB each, ~50 GB total) can be deleted after counting. | Trimmed `.fastq.gz` + index | 6x `.bam` files [temp] |
| HTSeq `2–7h/sample` | Counts how many reads aligned to each gene across all 6 samples. This count table is the direct input to statistical analysis. Parallelise across samples to save time. | `.bam` + `E745.gff` | `counts.txt` |
| DESeq2 (R) `few minutes` | Statistically compares read counts between BHI and serum for every gene. Normalises for sequencing depth differences and identifies significantly upregulated or downregulated genes in serum. | `counts.txt` | `serum_vs_BHI.csv` · `volcano_plot.pdf` |

> 🔄 **Alternative counter:** featureCounts (~12h for all 6 samples at once)
>
> 📌 **Expect:** ~27.8% genes differentially expressed · purine biosynthesis most upregulated in serum

---

## B5B · Tn-seq Analysis · ~2h · 💾 ~18 GB temp · parallel with B5A

| Tool | Description | Input | Output |
|---|---|---|---|
| BWA + SAMtools `<15 min/sample` | Maps Tn-seq reads to the genome to identify where each transposon insertion sits. Single-end reads due to how the Tn-seq library is prepared. BAM files (~1–2 GB each) can be deleted after TRANSIT. | Trimmed `.fastq.gz` (SE) + index | 9x `.bam` files [temp] |
| TRANSIT `~1–2h` | Compares insertion frequencies gene by gene between BHI and serum. Genes depleted in serum but present in BHI were essential for serum survival. | `.bam` (BHI + serum) + `E745.gff` | `BHI_vs_Serum.txt` · `BHI_vs_HSerum.txt` |

> 📌 **Expect:** *pyrK_2*, *pyrF*, *purD*, *purH*, *manY_2* depleted in serum

---

## B6 · Visualisation & Extras · all run in parallel

| Tool | Description | Input | Output |
|---|---|---|---|
| IGV | Interactive genome browser. Load genome, annotation, and BAM files to visually inspect read coverage across any gene of interest. | `.fasta` + `.gff` + `.bam` | Interactive view |
| BLAST + ACT `<1 min` | BLAST aligns your assembly against a reference genome. ACT displays the alignment visually, letting you spot structural differences like rearrangements or insertions between strains. | Assembly + reference `.fasta` | `.png` comparison |
| SAMtools + BCFtools `~90 min` | SAMtools calculates mapping statistics such as percentage of reads aligned and coverage depth. BCFtools additionally calls variants where your strain differs from the reference. | `.bam` files | `stats.txt` · `variants.vcf` |

---

## Day-by-day Schedule

### Day 1
Submit genome assembly immediately — runs overnight
- `Flye ~5h` → `BWA + Pilon ~12h`
- Run `B1 QC` while waiting

### Day 2
Assembly done — run in parallel
- `QUAST` · `BUSCO` · `MUMmerplot`
- `Prokka <5 min` → `eggNOGmapper ~13h` (overnight)
- 💾 Delete Pilon BAMs after assembly verified

### Day 3
Prokka done — run in parallel
- `RNA-seq: BWA + HTSeq + DESeq2 ~19h`
- `Tn-seq: BWA + TRANSIT ~2h`
- `MOB-suite` · `ABRicate` · `IGV` · `ACT` · `BCFtools`
- 💾 Delete Tn-seq BAMs after TRANSIT verified

### Day 4
All analyses complete
- Compare results to paper
- Begin write-up
- 💾 Delete RNA-seq BAMs after DESeq2 verified
