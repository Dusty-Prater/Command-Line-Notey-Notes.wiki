Welcome to the Command-Line-Notey-Notes wiki!

* [01: Working on a cluster](https://github.com/Dusty-Prater/Command-Line-Notey-Notes/wiki/01:-Working-on-a-cluster)
    * This page includes information on how to get help with the clusters, how to connect to them (simple and advanced), environmental variables, monitoring activity on the cluster, and persistent terminal sessions. 





## 2. Linux essentials
### 2.1 Navigation and locations
### 2.2 Listing files and using wildcards
### 2.3 Creating, copying, moving, renaming, and removing files
#### 1.2.4 File transfer: `scp` and `rsync`

### 2.4 Safe file names and project directory layout
### 2.5 Viewing and editing text files
### 2.6 Compressed files: `.gz`, `zcat`, `zless`, `gzip`
### 2.7 Searching and summarizing: `grep`, `sort`, `uniq`, `wc`, `cut`
### 2.8 Pipes, redirects, and loops
### 2.9 Command troubleshooting checklist

## 3. Software environments
### 3.1 Environment modules
### 3.2 Conda and `mamba`
### 3.3 Modules versus Conda: when to use each
### 3.4 Reproducibility: record software versions and commands

## 4. Running work on the cluster
### 4.1 Interactive work versus Slurm jobs
### 4.2 Anatomy of an Slurm script
### 4.3 CPU, memory, time, and temporary storage
### 4.4 Submit, monitor, cancel, and inspect jobs
### 4.5 Read `.out` and `.err` logs before rerunning
### 4.6 Arrays and running many samples safely

## 5. Biological sequence data
### 5.1 From tissue to DNA library to sequencing reads
### 5.2 Sequence types: DNA, RNA, proteins, reads, assemblies
### 5.3 Reference genomes and annotations
### 5.4 The file-format map
#### 5.4.1 FASTA: reference or assembled sequences
#### 5.4.2 FASTQ: raw reads plus base-quality scores
#### 5.4.3 SAM/BAM/CRAM: reads aligned to a reference
#### 5.4.4 VCF/BCF: called variants and genotypes
#### 5.4.5 GFF/GTF: gene and feature annotations
### 5.5 Coordinate systems and genome indexing

## 6. Sequence similarity and annotation
### 6.1 The question: “What is this sequence most similar to?”
### 6.2 BLAST
### 6.3 DIAMOND
### 6.4 Making and choosing databases
### 6.5 Reading hits: identity, coverage, bit score, E-value
### 6.6 Biological limits: homology, orthology, paralogy, function
### 6.7 Output formats and spreadsheet-ready tables

## 7. Reference-based variant workflow
### 7.1 The one-page pipeline map
### 7.2 Step 0: metadata and experimental design
### 7.3 Step 1: raw-read quality control with FastQC
### 7.4 Step 2: summarize samples with MultiQC
### 7.5 Step 3: trim/filter reads with fastp
### 7.6 Step 4: index the reference genome
### 7.7 Step 5: align reads with BWA-MEM2
### 7.8 Step 6: process, sort, index, and inspect BAM files
### 7.9 Step 7: call variants with bcftools
### 7.10 Step 8: normalize, merge, and combine VCFs
### 7.11 Step 9: filter variants, genotypes, sites, and samples
### 7.12 Step 10: view read/variant evidence in IGV or JBrowse
### 7.13 Step 11: annotate possible effects with SnpEff
### 7.14 Step 12: visualize SNPs and begin biological interpretation

## 8. Quality control and interpretation
### 8.1 What each quality measure means
### 8.2 Base quality versus mapping quality versus genotype quality
### 8.3 Read depth, missingness, allele balance, and allele frequency
### 8.4 Filtering is a biological and statistical decision
### 8.5 Common artifacts and what they look like
### 8.6 Manual validation at candidate sites
### 8.7 Analysis-specific filtering choices

## 9. Downstream population genomics
### 9.1 Build an analysis-ready genotype matrix
### 9.2 PCA and clustering
### 9.3 Genetic diversity and heterozygosity
### 9.4 Differentiation and \(F_{ST}\)
### 9.5 Relatedness, phylogeny, and admixture
### 9.6 Linkage disequilibrium and independence of loci
### 9.7 Connecting genetic patterns to geography, ecology, and evolution

## 10. Project templates and checklists
### 10.1 Standard project directory structure
### 10.2 New-analysis checklist
### 10.3 Per-command translation template
### 10.4 Per-sample metadata template
### 10.5 Run log and parameter record
### 10.6 Error-triage checklist