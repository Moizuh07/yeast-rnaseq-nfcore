# RNA-seq pipeline run and differential expression (yeast test data)

## Summary
End-to-end RNA-seq analysis with nf-core/rnaseq, followed by
differential expression in DESeq2. Uses the pipeline's built-in test dataset.

## Methods
- Pipeline: nf-core/rnaseq <version>, STAR + Salmon, run with Docker via Nextflow
- Command: nextflow run nf-core/rnaseq -profile test,docker --outdir ... -c low-mem.config
- QC: MultiQC (results/multiqc_report.html)
- DE: DESeq2, WT vs RAP1_UNINDUCED (2 vs 2), padj < 0.1

## Results
80 genes with nonzero counts; 5 called at padj < 0.1 (4 down, 1 up).
(table of the top genes here)
No gene passes padj < 0.05 together with |log2FC| > 1.

## Limitations
- Library type is perfectly confounded with condition: WT samples are
  paired-end and RAP1_UNINDUCED samples are single-end (MultiQC: samtools
  properly-paired %, Salmon library type ISR vs SR). DESeq2 cannot
  separate the two, so results are a workflow demonstration, not biology.
- Top hits may be multi-copy retrotransposon genes (unverified).
- Test dataset: ~50-200k reads per sample, 2 replicates per group.
- RAP1_IAA_30M has one replicate and was excluded from testing.

## Reproduce
(commands, R version, where to find software versions)
