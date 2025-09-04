# _A. pulchra_

## RNA-seq:

- Genes: https://gannet.fish.washington.edu/gitrepos/urol-e5/timeseries_molecular/D-Apul/output/02.20-D-Apul-RNAseq-alignment-HiSat2/apul-gene_count_matrix.csv

- Transcripts: https://gannet.fish.washington.edu/gitrepos/urol-e5/timeseries_molecular/D-Apul/output/02.20-D-Apul-RNAseq-alignment-HiSat2/apul-transcript_count_matrix.csv

   Code: https://github.com/urol-e5/timeseries_molecular/blob/main/D-Apul/code/02.20-D-Apul-RNAseq-alignment-HiSat2.md


## miRNA:

- `Apul_miRNA_counts_formatted.txt` - https://github.com/urol-e5/timeseries_molecular/raw/refs/heads/main/M-multi-species/output/10-format-miRNA-counts/Apul_miRNA_counts_formatted.txt

## lncRNA: 

- `lncRNA_counts.clean.filtered.txt` - https://gannet.fish.washington.edu/v1_web/owlshell/bu-github/timeseries_molecular/D-Apul/output/31.5-Apul-lncRNA-discovery/lncRNA_counts.clean.filtered.txt

## WGBS:

_Below are outputs from 3 Bismark runs (two with AS threshold of -0.6 and one with -0.8. The two -0.6 runs were done with slightly different pipelines). For matrices with sample coverage in all samples, ACR-225-TP1 was excluded because it had poor alignment_

| Species | Alignment Score | Sample coverage (n) | # CpGs   | Matrix                                                                                                                                          | Code                                                                                                              |
|:-------:|:---------------:|:-------------------:|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
|   Apul  |       -0.8      |         >= 1        | 12218185 | https://gannet.fish.washington.edu/metacarcinus/E5/20250903_meth_Apul/merged-WGBS-CpG-counts.csv                                                | https://shellywanamaker.github.io/405th-post/                                                                     |
|   Apul  |       -0.8      |         >=20        |  6566307 | https://gannet.fish.washington.edu/metacarcinus/E5/20250903_meth_Apul/merged-WGBS-CpG-counts_filtered_n20.csv                                   | https://shellywanamaker.github.io/405th-post/                                                                     |
|   Apul  |       -0.8      |       39 (all)      |   124487 | https://gannet.fish.washington.edu/metacarcinus/E5/20250903_meth_Apul/merged-WGBS-CpG-counts_filtered.csv                                       | https://shellywanamaker.github.io/405th-post/                                                                     |
|   Apul  |       -0.6      |         >=1         | 12087797 | https://gannet.fish.washington.edu/metacarcinus/E5/20250821_meth_Apul/merged-WGBS-CpG-counts.csv                                                | https://shellywanamaker.github.io/405th-post/                                                                     |
|   Apul  |       -0.6      |       39 (all)      |    96772 | https://gannet.fish.washington.edu/metacarcinus/E5/20250821_meth_Apul/merged-WGBS-CpG-counts_filtered.csv                                       | https://shellywanamaker.github.io/405th-post/                                                                     |
|   Apul  |       -0.6      |         >=1         | 12093025 | NA                                                                                                                                              | https://github.com/urol-e5/timeseries_molecular/blob/main/D-Apul/code/22.5-Apul-multiomic-machine-learning-sr.Rmd |
|   Apul  |       -0.6      |       39 (all)      |    96785 | https://gannet.fish.washington.edu/gitrepos/urol-e5/timeseries_molecular/D-Apul/output/22.5-Apul-multiomic-SR/Apul-filtered-WGBS-CpG-counts.csv | https://github.com/urol-e5/timeseries_molecular/blob/main/D-Apul/code/22.5-Apul-multiomic-machine-learning-sr.Rmd |

- CpG Loci:  https://github.com/urol-e5/timeseries_molecular/blob/main/D-Apul/output/22.5-Apul-multiomic-SR/Apul-filtered-WGBS-CpG-counts.csv

  Code: https://github.com/urol-e5/timeseries_molecular/blob/main/D-Apul/code/22.5-Apul-multiomic-machine-learning-sr.Rmd

- CpG Loci: https://gannet.fish.washington.edu/metacarcinus/E5/20250821_meth_Apul/merged-WGBS-CpG-counts_filtered.csv 

  Code : https://shellywanamaker.github.io/405th-post/)

## Genomic variants:

- called from RNA-seq fastqs: https://gannet.fish.washington.edu/metacarcinus/E5/20250722_rnavar_Apul/result/variant_calling/Apul.rnavar.merged-filtered-true.vcf.gz
     - code: https://shellywanamaker.github.io/407th-post/


- called from WGBS fastqs: https://gannet.fish.washington.edu/metacarcinus/E5/20250717_biscuit_Apul/merged-filtered-true.vcf.gz
     - code: https://shellywanamaker.github.io/406th-post/

---

# _P. evermanni_


## RNA-seq:

- Genes: https://gannet.fish.washington.edu/gitrepos/urol-e5/timeseries_molecular/E-Peve/output/02.20-E-Peve-RNAseq-alignment-HiSat2/peve-gene_count_matrix.csv

- Transcripts: https://github.com/urol-e5/timeseries_molecular/blob/main/E-Peve/output/02.20-E-Peve-RNAseq-alignment-HiSat2/peve-transcript_count_matrix.csv

Code:

- https://github.com/urol-e5/timeseries_molecular/blob/main/E-Peve/code/02.20-E-Peve-RNAseq-alignment-HiSat2.md

## miRNA:

- `Peve_miRNA_counts_formatted.txt` - https://github.com/urol-e5/timeseries_molecular/raw/refs/heads/main/M-multi-species/output/10-format-miRNA-counts/Peve_miRNA_counts_formatted.txt

## lncRNA: 

- `lncRNA_counts.clean.filtered.txt` - https://gannet.fish.washington.edu/v1_web/owlshell/bu-github/timeseries_molecular/E-Peve/output/12-Peve-lncRNA-discovery/lncRNA_counts.clean.filtered.txt


## WGBS:
_Matrix excludes POR-73-TP2 because it had poor alignment (see [multiqc](https://gannet.fish.washington.edu/metacarcinus/E5/Pevermanni/20250619_methylseq/multiqc/bismark/multiqc_report.html))_

- CpG Loci: https://gannet.fish.washington.edu/metacarcinus/E5/Pevermanni/20250821_meth_Peve/merged-WGBS-CpG-counts_filtered.csv (nb: https://shellywanamaker.github.io/404th-post/)

Code: https://github.com/urol-e5/timeseries_molecular/blob/main/E-Peve/code/11-Peve-bismark.md and https://github.com/urol-e5/timeseries_molecular/blob/main/E-Peve/code/11.1-Peve-WGBS-merge-cov-files.sh

## Genomic variants:

- called from RNA-seq fastqs: https://gannet.fish.washington.edu/metacarcinus/E5/Pevermanni/20250722_rnavar/result/variant_calling/Peve.rnavar.merged-filtered-true.vcf.gz
     - code: https://shellywanamaker.github.io/407th-post/

- called from WGBS fastqs: https://gannet.fish.washington.edu/metacarcinus/E5/Pevermanni/20250717_biscuit_Peve/Peve.biscuit.merged-filtered-true.vcf.gz
     - code: https://shellywanamaker.github.io/406th-post/

---
# _P. tuahiniensis_

## RNA-seq:

- Genes: https://gannet.fish.washington.edu/gitrepos/urol-e5/timeseries_molecular/F-Ptua/output/02.20-F-Ptua-RNAseq-alignment-HiSat2/ptua-gene_count_matrix.csv

- Genes: https://gannet.fish.washington.edu/metacarcinus/E5/Ptuahiniensis/20250421_RNAseq/salmon.merged.gene_counts.tsv (nb: https://shellywanamaker.github.io/400th-post/)

- Transcripts: https://github.com/urol-e5/timeseries_molecular/blob/main/F-Ptua/output/02.20-F-Ptua-RNAseq-alignment-HiSat2/ptua-transcript_count_matrix.csv

Code:

- https://github.com/urol-e5/timeseries_molecular/blob/main/F-Ptua/code/02.20-F-Ptua-RNAseq-alignment-HiSat2.md

## miRNA:

`Ptuh_miRNA_counts_formatted.txt` - https://github.com/urol-e5/timeseries_molecular/raw/refs/heads/main/M-multi-species/output/10-format-miRNA-counts/Ptuh_miRNA_counts_formatted.txt

## WGBS:

- CpG Loci: https://gannet.fish.washington.edu/metacarcinus/E5/Ptuahiniensis/20250821_meth_Ptua/merged-WGBS-CpG-counts_filtered.csv (nb: https://shellywanamaker.github.io/404th-post/)

Code:https://github.com/urol-e5/timeseries_molecular/blob/main/F-Ptua/code/02.22-F-Ptua-EMseq-alignment-Bismark.md and https://github.com/urol-e5/timeseries_molecular/blob/main/F-Ptua/code/02.23-F-Ptua-EMseq-mergeCov.sh

## Genomic variants:

- called from RNA-seq fastqs: https://gannet.fish.washington.edu/metacarcinus/E5/Ptuahiniensis/20250721_rnavar/result/variant_calling/Ptua.rnavar.merged-filtered-true.vcf.gz
     - code: https://shellywanamaker.github.io/407th-post/

- called from WGBS fastqs: https://gannet.fish.washington.edu/metacarcinus/E5/Ptuahiniensis/20250714_biscuit/Ptua.biscuit.merged-filtered-true.vcf.gz
     - code: https://shellywanamaker.github.io/401th-post/