# Computational Bioinformatics and Genomic Data Analysis

**Language:** Python  
**Environment:** Jupyter Notebook / JupyterHub  
**Libraries:** Biopython, pandas, NumPy, Matplotlib, PySAM  
**Tools:** BLAST, MUSCLE, Regular Expressions

## Overview

This repository contains a collection of computational bioinformatics exercises completed as part of BIO362 at the University of Toronto.

The notebooks explore computational approaches to biological sequence analysis, comparative genomics, molecular evolution, phylogenetics, gene annotation, next-generation sequencing, and genome-wide association studies.

The exercises combine Python programming with biological data processing, algorithmic problem-solving, quantitative analysis, and scientific interpretation.

## Repository Contents

| Lab | Topic | Computational Techniques |
|---|---|---|
| Lab 2 | BLAST | Sequence similarity searches, file parsing, comparative genomics |
| Lab 3 | Sequence Alignment | Biopython, DNA translation, multiple sequence alignment |
| Lab 4 | Phylogenetics | Neighbour-joining, maximum parsimony, consensus trees |
| Lab 5 | Pattern Recognition | Regular expressions, sequence motifs, microsatellites |
| Lab 6 | Gene Annotation | Reading frames, open reading frames, GFF parsing |
| Lab 7 | Next-Generation Sequencing | PHRED scores, SAM/BAM processing, sequence coverage |
| Lab 8 | Genomic Variation and Association Mapping | GWAS, SNP filtering, statistical visualization |

## Lab 2 — BLAST and Comparative Genomics

Explores biological sequence similarity searches and computational analysis of BLAST outputs.

### Implemented Exercises

- Reading and processing biological sequence files.
- Extracting protein identifiers from FASTA headers.
- Extracting GenInfo Identifiers (GIs) from BLAST results.
- Calculating average sequence divergence between human and chimpanzee mRNA alignments.
- Calculating ratios of insertion/deletion events to nucleotide substitutions.
- Exploring alignment lengths, bit scores, and homologous sequence relationships through additional practice exercises.

### Tools and Concepts

BLASTp, BLASTn, FASTA, tabular data parsing, comparative genomics, sequence similarity.

## Lab 3 — Biological Sequence Alignment

Introduces Biopython for biological sequence manipulation and comparative sequence analysis.

### Implemented Exercises

- Parsing single-record and multi-record FASTA files using `Bio.SeqIO`.
- Translating nucleotide sequences into amino acid sequences.
- Filtering biological sequences based on gene identifiers.
- Processing multiple sequence alignments using `Bio.AlignIO`.
- Quantifying alignment gaps in BRCA1 sequences.
- Identifying sequence differences between human and chimpanzee BRCA1 alignments.

### Tools and Concepts

Biopython, SeqIO, AlignIO, MUSCLE, sequence translation, multiple sequence alignment.

## Lab 4 — Phylogenetics and Molecular Evolution

Explores computational methods for reconstructing and interpreting evolutionary relationships.

### Implemented Exercises

- Parsing phylogenetic trees in Newick and NEXUS formats.
- Pruning phylogenetic trees to retain selected taxa.
- Rooting trees using designated outgroups.
- Calculating evolutionary distances between species.
- Estimating nucleotide substitutions from genetic distances and alignment lengths.
- Constructing maximum parsimony trees using nearest-neighbour interchange.
- Generating majority-rule consensus trees from multiple phylogenetic trees.
- Visualizing and interpreting evolutionary relationships.

### Tools and Concepts

`Bio.Phylo`, neighbour-joining, maximum parsimony, nearest-neighbour interchange, consensus trees, evolutionary distances.

## Lab 5 — Biological Pattern Recognition

Applies regular expressions to identify biologically meaningful patterns in nucleotide and protein sequences.

### Implemented Exercises

- Identifying conserved amino acid motifs in protein sequences.
- Detecting simple sequence repeats (SSRs).
- Identifying candidate mRNA sequences using start codons, stop codons, and poly-A tails.
- Extracting species names from protein annotations.
- Locating conserved protein motifs using match coordinates.
- Identifying restriction enzyme recognition sites and estimating fragment counts.

### Tools and Concepts

Python `re` module, regular expressions, sequence motifs, microsatellites, restriction sites, biological pattern matching.

## Lab 6 — Gene Annotation and Coding Sequence Analysis

Investigates computational approaches to identifying and extracting protein-coding regions from genomic sequences.

### Implemented Exercises

- Organizing biological sequence records using dictionaries.
- Translating the *Escherichia coli* genome across all six reading frames.
- Searching translated sequences for candidate open reading frames using regular expressions.
- Extracting coding sequence (CDS) regions using genomic coordinates.
- Handling forward and reverse DNA strands.
- Processing GFF annotation files.
- Reconstructing coding sequences from multiple annotated regions in *Chlamydomonas reinhardtii*.
- Translating reconstructed coding sequences into amino acid sequences.

### Tools and Concepts

Biopython, GFF, genomic coordinates, reading frames, open reading frames, reverse complements, gene annotation.

## Lab 7 — Next-Generation Sequencing

Explores sequencing quality assessment, read alignment processing, and genomic coverage estimation.

### Implemented Exercises

- Constructing dictionaries for PHRED quality score encoding.
- Converting FASTQ ASCII quality characters into numerical PHRED scores.
- Developing reusable functions for sequencing quality analysis.
- Calculating average read quality.
- Processing SAM and BAM alignment files using PySAM.
- Counting aligned sequencing reads across the 17 chromosomes of *Chlamydomonas reinhardtii*.
- Developing a function to estimate sequencing coverage within a specified genomic region.

### Implemented Functions

| Function | Purpose |
|---|---|
| `quality_to_list()` | Converts FASTQ quality strings into numerical PHRED scores |
| `average_quality()` | Calculates average read quality and returns its ASCII representation |
| `seq_coverage()` | Estimates sequencing coverage within a specified genomic interval |

### Tools and Concepts

PySAM, FASTQ, SAM, BAM, PHRED scores, read alignment, sequencing coverage.

## Lab 8 — Genomic Variation and Association Mapping

Introduces computational analysis and visualization of genome-wide association study (GWAS) data using an educational dataset.

### Implemented Exercises

- Importing and examining GWAS datasets using pandas.
- Selecting and filtering genomic data within DataFrames.
- Extracting chromosome positions and nucleotide information.
- Transforming p-values using the negative base-10 logarithm.
- Identifying candidate SNPs using a specified statistical threshold.
- Developing reusable functions for statistical visualization.
- Generating p-value histograms.
- Constructing chromosome-specific Manhattan plots.
- Interpreting patterns of genomic association.

### Implemented Functions

| Function | Purpose |
|---|---|
| `p_hist()` | Generates a histogram of GWAS p-values |
| `manhattan()` | Generates a chromosome-specific Manhattan plot |

### Tools and Concepts

pandas, NumPy, Matplotlib, GWAS, SNPs, statistical significance, genomic data visualization.

## Biological Data Formats

The notebooks provide practical experience working with several widely used bioinformatics file formats:

| Format | Application |
|---|---|
| FASTA | Nucleotide and protein sequence storage |
| FASTQ | Sequencing reads and quality scores |
| GFF | Genomic feature annotations |
| SAM | Sequence alignment records |
| BAM | Binary sequence alignment records |
| Newick | Phylogenetic tree representation |
| NEXUS | Phylogenetic datasets and trees |
| TSV | Tabular genomic and association data |

## Technical Skills Demonstrated

### Programming and Software Development

- Python programming
- Reusable function development
- Dictionaries, lists, and structured data processing
- File parsing and manipulation
- Regular expressions
- Conditional logic and iterative algorithms
- Jupyter Notebook workflows

### Computational Biology and Bioinformatics

- Biological sequence analysis
- Comparative genomics
- Multiple sequence alignment
- Phylogenetic reconstruction
- Molecular evolution
- Gene annotation
- Next-generation sequencing analysis
- Genome-wide association analysis

### Data Science and Visualization

- DataFrame manipulation
- Statistical transformations
- Genomic data filtering
- Quantitative biological analysis
- Histogram and scatter plot generation
- Scientific interpretation of computational results

## Dependencies

The primary Python dependencies can be installed using:

```bash
pip install biopython pandas numpy matplotlib pysam jupyter
```

Some notebooks additionally require BLAST, MUSCLE, course-provided datasets, and the BIO362 exercise validation package.

The notebooks were originally developed and executed within the University of Toronto JupyterHub environment. Reproducing all exercises locally may require additional data files and environment configuration.

## My Contributions

The notebooks contain instructor-provided explanations, demonstrations, exercise prompts, and validation code.

I independently implemented the solutions to the programming exercises, applying the computational and biological concepts introduced throughout the course.

My work includes biological data processing, sequence analysis, algorithmic problem-solving, reusable Python functions, statistical visualization, and interpretation of computational results.


Course-provided instructional materials and datasets remain the intellectual property of their respective authors and providers.
