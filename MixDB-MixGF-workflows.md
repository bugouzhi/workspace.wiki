The mixdb and mixgf workflows share most of the steps except that mixgf has an additonal step of computing probability (i.e. step four).  Descriptions of each steps are below:

1. Merge input fasta files into a combined fasta file
   * action-name: mergeSequences
   * input: 
       ** sequence: a directory contains all input fasta sequence files
   * output:
       ** mergedSequence: a combined fasta sequence file

2. Generate decoy sequences and append to the combined fasta sequence file
   * action-name: MixDBDecoy2
   * input:
       ** mergedSequence: a combined fasta sequence file
   * output: 
       ** mergedDecoySequence: a fasta file with decoy protein sequence appended at the end

3. Search query spectra against sequence database using MixDB
   * action-name: MixDB
   * input: 
        ** spectrum: a directory containing query spectra
        ** mergedDecoySequence: fasta file with decoy protein sequence appended at the end
        ** params: the parameter file from workflow
   * output:
        ** mixDBReulst: a result file from MixDB which contains the top-scoring peptide pair per query spectrum

4. Computing spectral probability for peptide/peptide spectrum matches from MixDB
    * action-name: MixGF
    * input:
        ** MixDBResult: a result file from MixDB which contains the top-scoring peptide pair per query spectrum
        ** spectrum: a folder containing query spectra
        ** params: the parameter file from workflow
    * output: 
        ** mixgfResult: a directory containing result files that contains same information as mixdb results, but with additional columns for the different spectral probabilities 

 5. Merge search results from MixGF
     * action-name: merge
     * input:
         ** mixgfResult:  a directorry containing mixgf results
     * output: 
         ** mergedResult: a combine file containing all mixgf results

 6. Filter results by enforcing a fdr using TDA approach
    * action-name: MixGFfilter
    * input:
         ** mergedResult: a combined file containing mixgf results
         ** params: parameter file from workflow
    * output: 
         ** finalResult: a file containing result that pass the specified FDR
