2) MSPLIT - DIA
MSPLIT-DIA workflow contains five steps:

  1. Merge multiple spectral library into a single combined library
   * action-name: mergeLib
   * input: 
       ** speclibs:  a directory contain all input spectral libraries
   * output: mergedLib 
       ** mergedLib: a combined file that have all spectral libraries concatenated
 
  2. Merge fasta sequence files into a combined fasta files. <br>
    A fasta sequence file containing the proteome of interested is needed if one wants to generate quantification exports subsequently from the workflow (see step six).  This is because msplit-dia will map the identified peptides to their parent proteins and determine which peptides are unique in order to decide which peptides to used for quantification.  
   * action-name: mergeSequence
   * input: 
       ** seqdb: a directory contain all input fasta files
   * output:
       ** mergedSequence =  a merged fata file
 
  3. Search query spectra against the spectral library using msplit-dia
    * action-name: SWATHMSPLIT
    * input: 
        ** specs: a directory containing all query spectra
        ** params: parameter file from the workflow
        ** mergedLib: the combined spectral library file;
    * output: 
        ** MsplitOut = a file containing the search results output from msplit-dia
  
  4. Filter the search result using a TDA approach to enforce a FDR
    *  action-name: SWATHMSPLITFIlter
    *  input: 
         ** MsplitOut: the search result output from msplit-dia
         ** params: the parameter file from workflow
    *  output: 
         ** filteredResult: the filtered search result after enforcing a certain FDR

  5. Export quantification results for identified peptides/proteins.  <br>
   MSPLIT-DIA generates quantification results in the form of spectral count for identified proteins in the format that is recognizable by SAINT.  It will also generates input assay libraries for targeted quantification tools (e.g. PeakView)
    * action-name: SWATHWQuant
    *  input:
           ** filteredResult: the FDR-filtered results from MSPLIT-DIA
    *  output: 
           ** quantExport: a folder that contains the export files; depending on which options are turn on protein spectral count results or input assays libraries for targeted tools will be generated