## circRNA identification
1. Map RNAseq to genome using bwa. The mapped sam will be used for circRNA calling.
    * bwa mem -T 19 GRCh38.d1.vd1.fa RNAseq_R1.fastq RNAseq_R2.fastq -o bwa-pe-for-CIRI.sam

2. circRNA calling using CIRI.
    * perl CIRI2.pl 16 -I bwa-pe-for-CIRI.sam -O results_CIRI.txt -F GRCh38.d1.vd1.fa -A genome/UCSC_hg38_refseq_05_24_2019_with_gene_symbol_isoform_fixed.gtf


## Prepare index for linear and circRNA quantification

## Run RSEM to quantifiy linear and circRNA isoforms

## Summarize RSEM output