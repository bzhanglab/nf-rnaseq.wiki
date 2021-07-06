## circRNA identification
1. Map RNAseq to genome using bwa. The mapped sam will be used for circRNA calling.
    * bwa mem -T 19 GRCh38.d1.vd1.fa RNAseq_R1.fastq RNAseq_R2.fastq -o bwa-pe-for-CIRI.sam

## Prepare index for linear and circRNA quantification

## Run RSEM to quantifiy linear and circRNA isoforms

## Summarize RSEM output