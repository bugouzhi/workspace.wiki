MSPLIT-DIA Guide
The code for MSPLIT-DIA is stored in the folder MS.  This is folder generally contain the latest development of all tools and methods.  Therefore there are many classes in this folder.  Below we outline he core class that are important for the MSPLIT-DIA algorithms.

* SWATHMSPLITSearch
  This class is the main entry point of MSPLIT-DIA algorithm.  It contain all the different search methods for searching DIA data.  It is also responsible for setting up all the appropriate parameters for the algorithms.  Some are inputs from users (e.g mass tolerance), others are determined from the data (e.g. SWATH cycle).  

* ConsensusSpectrumReader
  The name is slightly misleading since it was originally created to read multiple consecutive spectra from DIA data and use the consensus information to increase signal-to-noise ratio.  It later was expanded to also contain various methods that compute retention-time correlation of peaks and several  other statistics that utilizes the retention-time aspects of DIA data.

* SWATHStatistics
  This class contain various method to calculate statistics about DIA data and also their similarity matches to library spectra.   

* SWATHUtils
  Utility methods for analyzing SWATH/DIA data.

* TDAStat
  This class mainly deal with the raw result of MSPLIT-DIA search (actually it is a general class that was used to deal with the search results from various other tools).  It mainly contain methods use to filter the raw search results using various approaches such as the Target/Decoy Approaches.  It also contains method to compute FDR on various level (i.e. PSM/Peptide/Protein) and also provide various mappings between PSMs<->Peptide<->Protein in the search result.  So user can query the results or manipulate them in various ways (e.g. get all the results that are below 1% pepFDR and map unique to one proteins etc...)

* RTAligner
  This class contain methods that align the RT space between a set of reference peptides (e.g library peptides) and another sets (e.g. query).  Currently it implements a linear regression methods to calculate a optimal linear transform between the two retention-time space

