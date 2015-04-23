SNP ID
This workflow identified peptides with single-nucleotide-polymorphism (SNP).  It extends the MSPLIT_MSGFDB_MODa_2PASS workflows, please see details of that workflow.  Below we briefly outline the steps of the original two pass workflow and the extension we added.  The original two-pass workflow work by searching the data using three tool, each searching a larger search space, identified spectra from one tool is removed from consideration for the other tools.  The overall flow for identification goes like this (in parrellel it also builds a spectral network of the clustered spectra): <br>

MSCluster --> MSPLIT Search --> MSGFDB Search --> MODa search (against only identified proteins) --> Spectral count and various summary statistics

To identify peptides with SNP we follow the similar two-pass search procedure to reduce search space: by first identify a set of proteins and then only consider the SNP mutations on this subset of identified proteins.  The overall flow goes like follow:

MSCluster --> MSPLIT Search --> MSGFDB Search (against all sequences without SNP) --> MSGFDB Search (against identified sequences and with SNP) --> MODa search (against only identified proteins sequence) --> Spectral count and summary statistics