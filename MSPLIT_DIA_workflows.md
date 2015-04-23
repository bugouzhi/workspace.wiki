2) MSPLIT - DIA
MSPLIT-DIA workflow contains five steps:

  1. Merge multiple spectral library into a single combined library
   * action-name: mergeLib
   * input: 
       ** speclibs:  a directory contain all input spectral libraries
   * output: mergedLib 
       ** mergedLib: a combined file that have all spectral libraries concatenated
 
  2. Merge fasta files into a combined fasta files. <br>
    A fasta sequence file containing the proteome of interested is needed if one wants to generate quantification exports subsequently from the workflow (see step six).  This is because msplit-dia will map the identified peptides to their parent proteins and determine which peptides are unique in order to decide which peptides to used for quantification.  
   * action-name: mergeSequence
   * input: seqdb = a directory contain fasta files
   * output: mergedSequence = merged fata file
 
  3. Search query spectra against the spectral library
    * action: SWATHMSPLIT
    * input: specs = query spectra; params = parameters; mergedLib = the combined spectral library file;
    * output: MsplitOut = the search result output
  
  4. Filter the search result using a TDA approach and enforcing a FDR
    *  action: SWATHMSPLITFIlter
    *  input: MsplitOut = the search result output from SWATHMSPLIT
    *  output: filteredResult = the filtered search result after enforcing certain FDR

  5. Produce quantification for identified proteins.  MSPLIT-DIA will generate quantifiaiton information in the form of spectral count for SAINTInput.  It will also generates input assay libraries for targeted tools (e.g. PeakView)
    * action = SWATHWQuant
    *  input: filtered result = filtered results from MSPLIT-DIA
    *  output: quantExport = a folder for output files for quantification; depending on which export options is turn on, the output files for different export