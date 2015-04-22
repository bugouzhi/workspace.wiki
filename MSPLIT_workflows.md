1) MSPLIT
The msplit workflow is relatively simple it has the following six steps:
  1. Generate decoy spectral library from input library.
  action: createDecoyLib
  input: specLibs = a directory of all input spectral libraries 
  output: concatLibs = a directory of spectral libraries with decoys appended at the end

  2. Merge spectral libraries into one combined spectral library
  action: mergeLib
  input: a directory of spectral library
  output: a combined spectral library

  3. Index spectral library by parentmass
  action: indexLib
  input: the combined spectral library
  output: indexed library file
 
  4. Search query spectra against library
   action: msplit
   input: spec = query spectra;  params = the parameter files; indexLib = the indexed spectral library;
   output: MsplitOut = search results

  5. Perform SVM classification of matches from search
  action: MSPLITFilter
  input: search result from msplit
  output: search result with svm scores added

  6. FDR filter using TDA
  action: filterResult
  input: msplit results after SVM classification
  output: Filtered results 

  

2) MSPLIT - DIA
MSPLIT-DIA workflow is similar to MSPLIT workflow with some additional nodes for quantifiation.
   1. Merge multiple spectral library into a single combined library
   action: mergeLib
   input: speclibs = the directory contain all spectral libraries
   output: mergedLib = a combined mgf for all the spectral libraries

   2. Merge fasta files into a combined fasta files 
   For MSPLIT-DIA, a fasta file contain the proteome where the data is from is needed, since 
   for subsequent steps we need to map the identified peptides to their parent proteins and 
   determined whether the mapping is unique or not.
   action: mergeSequence
   input: seqdb = a directory contain fasta files
   output: mergedSequence = merged fata file
    
   3. Search query spectra against the spectral library
     action: SWATHMSPLIT
     input: specs = query spectra; params = parameters; mergedLib = the combined spectral library file;
     output: MsplitOut = the search result output

   4. Filter the search result using a TDA approach and enforcing a FDR
      action: SWATHMSPLITFIlter
      input: MsplitOut = the search result output from SWATHMSPLIT
      output: filteredResult = the filtered search result after enforcing certain FDR

   5. Produce quantification for identified proteins.  MSPLIT-DIA will generate quantifiaiton information in the form of spectral count for SAINTInput.  It will also generates input assay libraries for targeted tools (e.g. PeakView)
      action = SWATHWQuant
      input: filtered result = filtered results from MSPLIT-DIA
      output: quantExport = a folder for output files for quantification; depending on which export options is turn on, the output files for different export
   