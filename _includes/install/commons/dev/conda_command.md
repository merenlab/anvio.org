``` bash
conda install -y -c conda-forge -c bioconda python=3.10 \
        sqlite=3.46 prodigal mcl "muscle>=5,<6" famsa hmmer diamond \
        blast bowtie2 graphviz "samtools>=1.9" trimal iqtree trnascan-se \
        fasttree r-base r-tidyverse r-optparse r-stringi r-magrittr \
        bioconductor-qvalue meme ghostscript nodejs=20.12.2 llvmlite numba

# try this separately, if it doesn't install, don't worry (it is sad, but OK):
conda install -y -c bioconda fastani
```
