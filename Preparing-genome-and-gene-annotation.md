
### Genome
Genome in a single fastq is required. This is an example of Human GRCh38 genome http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/GRCh38.p13.genome.fa.gz

### Matched gene annotation
Matched gene annotation in [GTF](https://genome.ucsc.edu/FAQ/FAQformat.html#format4) format (Not [GFF](https://genome.ucsc.edu/FAQ/FAQformat.html#format3) format) is needed. The huamn Gencode V34 annotation in GTF format can be found here http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_34/gencode.v34.basic.annotation.gtf.gz.   

### bwa index of selected genome
A [bwa](http://bio-bwa.sourceforge.net/bwa.shtml) index of selected genome will be built for circular RNA identification using [CIRI2](https://sourceforge.net/projects/ciri/files/CIRI2/). The command used to index genome is: **bwa index GRCh38.p13.genome.fa**
