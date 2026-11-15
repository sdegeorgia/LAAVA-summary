# LAAVA: Long-read Adeno-Associated Virus Analysis

This repository is a summary of an analysis workflow I co-developed at the Genome Engineering & Stem Cell Center (GESC), McDonnell Genome Institute, Washington University in St. Louis. The code is not public because it was written at an academic core facility for internal use. This page describes what the workflow does, what my role was, and where its limits are.

## Background

The core developed a method for creating mouse and cell-line models with multi-kilobase knock-ins by delivering several rAAV donors in sequence. To check the edited genomes, the lab sequences the target region with nanopore long reads after probe-based capture (LOCK-seq). LAAVA is the analysis workflow I built, together with Monica Sentmanat, to answer the questions clients asked about each sample:

- Did the insert integrate, and in which animals or clones?
- Where did it integrate?
- Is it a full or partial insertion? Is it concatenated, or present in multiple copies?
- Are there integrations at other places in the genome?

The method is described in Sentmanat et al., Nucleic Acids Research (2026), doi:10.1093/nar/gkag237. (acknowledged in paper for technical assistance.)

## What the workflow does

1. Reads sample and project information from a metadata CSV: sample name, project name, donor reference, FASTQ location, output location, and positions to mark on coverage plots (for example, homology arms).
2. Aligns each sample's reads to the project's donor construct with minimap2. Keeping only reads that map to the construct removes background reads.
3. Re-aligns the construct-mapped reads to the host genome (for example, mm39), so the genomic sequence on either side of the construct becomes visible.
4. Assembles the construct-mapped reads with Canu. I inspected the resulting contigs in SnapGene.
5. Produces QC and summary files: capture efficiency (the fraction of reads that map to the construct), flagstat, depth, the percentage of positions above coverage thresholds (25x to 200x), read-length distributions, per-chromosome read counts, and a BED file of alignment positions.
6. Plots the results in R.

## What it does not do

The workflow does not call integration events by itself. Deciding whether a sample had a correct knock-in, a concatemer, or a random integration was done by reviewing the alignments in IGV, looking at the assembled contigs, and comparing the coverage profile across the construct. In the published work, important junctions were then confirmed by PCR.

## My role

Developed with Monica Sentmanat, the lead bioinformatician. I implemented, tested and optimized the workflow (with AI assistance) and ran it on client projects, preparing the QC summaries, coverage plots and assembled contigs for client reports.

## Tools

| Tool | Purpose |
|------|---------|
| minimap2 | Long-read alignment to the construct and to the genome |
| samtools | BAM processing, flagstat, depth, FASTQ extraction |
| Canu | De novo assembly of construct-mapped reads |
| R (ggplot2, dplyr, readr, stringr) | Summary statistics and plots |
| IGV, SnapGene | Manual review of alignments and contigs |
| Bash | Workflow logic |


## Inputs

- Sample metadata CSV
- FASTQ files, in a directory named `fastq_files` 
- Donor construct FASTA files, one per project
- Full host genome FASTA (for example, mm39)

## Outputs

For each sample: sorted BAMs for both alignments, flagstat and depth files, per-position coverage, construct-mapped reads as FASTQ, read lengths, a BED file of alignment positions on the genome, per-chromosome counts, and Canu assembly folders. Across samples: a coverage summary and a secondary-alignment summary.

Plots:

- `combined_capture_efficiency_plot.png` and `combined_capture_count_plot.png`
- `combined_coverage_plot.png` (percentage of positions above each coverage threshold)
- `combined_violin_plot.png` (read lengths)
- `secondary_alignment_mapping_rates.png` and `secondary_alignment_read_counts.png`
- `coverage_plot_<project>.png` (log2 normalized depth along the construct, with the marked positions)

## Known limitations

- Per-chromosome counts include every alignment record (including secondary and supplementary alignments), so they are not counts of unique reads.
- Some summary statistics are read from fixed lines of the samtools flagstat output, which depends on the samtools version.
- The Canu genome size (15k) and a fallback reference length are hard-coded for the constructs we worked with.
- Coverage after probe capture is uneven, so copy number estimated from coverage is approximate.
- Calling integration events depends on manual review.

## Citation

If you use the approach, please cite the paper above. Dependencies:

- Li H. Minimap2: pairwise alignment for nucleotide sequences. Bioinformatics (2018).
- Koren S. et al. Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation. Genome Research (2017).
- Li H. et al. The Sequence Alignment/Map format and SAMtools. Bioinformatics (2009).
