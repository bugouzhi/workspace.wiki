SNP ID
This workflow identified peptides with single-nucleotide-polymorphism (SNP).  It extends the MSPLIT_MSGFDB_MODa_2PASS workflows, please see details of that workflow.  Below we briefly outline the steps of the original two pass workflow and the extension we added.  The original two-pass workflow work by searching the data using three tool, each searching a larger search space, identified spectra from one tool is removed from consideration for the other tools.  The overall flow for identification goes like this (in parrellel it also builds a spectral network of the clustered spectra): <br>

MSCluster --> MSPLIT Search --> MSGFDB Search --> MODa search (against only identified proteins) --> Spectral count and various summary statistics

Here 