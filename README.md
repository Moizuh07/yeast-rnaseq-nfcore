# RNA-seq with nf-core/rnaseq and DESeq2: workflow demonstration (yeast test data)

Demonstration of an end-to-end, containerized RNA-seq workflow on the nf-core
pipeline's built-in test dataset. Not a biological study.

## Methods
- Pipeline: nf-core/rnaseq [version from pipeline_info], Nextflow 26.10.3, Docker
- Alignment/quantification: STAR + Salmon
- QC: FastQC, Trim Galore, RSeQC, Qualimap, dupRadar, aggregated in MultiQC 1.35
- Differential expression: DESeq2, WT vs RAP1_UNINDUCED (2 vs 2 replicates)
- RAP1_IAA_30M_REP1 excluded (one replicate, cannot be tested)

## Results
80 genes had nonzero counts; 5 were significant at padj < 0.1 (4 down, 1 up).

| Gene | baseMean | log2FC | padj |
|---|---|---|---|
| YAR009C | 25002.6 | -0.76 | 1.1e-11 |
| YAR010C | 9126.8 | -0.80 | 1.1e-11 |
| YAL038W | 8793.1 | -0.49 | 8.8e-6 |
| YAL035W | 600.5 | -0.44 | 0.035 |
| YAL061W | 19.7 | +1.89 | 0.076 |

No gene passes padj < 0.05 together with |log2FC| > 1.
Full table: results/deseq2_WT_vs_UNINDUCED.csv. QC: results/multiqc_report.html.

## Limitations
- Library type is perfectly confounded with condition: WT samples are
  paired-end and RAP1_UNINDUCED samples are single-end (MultiQC: properly
  paired %, Salmon library type ISR vs SR). DESeq2 cannot separate the two,
  so the gene list should not be read as biology.
- The top two genes may be multi-copy retrotransposon genes, which map
  ambiguously (unverified hypothesis).
- Test data: about 50-200k reads per sample, 2 replicates per group.

## Reproduce
nextflow run nf-core/rnaseq -profile test,docker --outdir results_nf -c low-mem.config
Rscript analysis/deseq2.R
