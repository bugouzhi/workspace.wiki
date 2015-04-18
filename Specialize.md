Specialize
Specialize is a tool for identifying peptides with complex PTM.  Currently the complex PTM is usually another peptides (e.g  SUMOylated petpides).  This tool extends MixDB model by introducing a linked peptide scoring models.  It share most of the basic framework with MixDB.  Below we outline important classes:

LinkedPeptide - This class model a linked peptides.  It follow the conceptual model of modelling a linked peptide as two regular peptide (i.e. Peptide class) with PTM.  It also contain methods that allow one to figure where the linkage position is.

PTM - This class is the data model for the PTM.  It also contain various utility methods of modifying a peptide object to add PTMs on the peptides

TheoreticalSpectrum and LabelledPeaks  - For linked peptides since we want to differentiate between linked fragments (i.e. fragment ions that carries the linked fragments) v.s. unlinked fragments (i.e the regular fragment ion seen in conventional linear peptides).  In this package the Theoreteical class and labelledPeaks class contain additional methods that tells whether a peaks is from a linked fragments or not 


LinkedPeptidePeakScoreLearner - This class learns the score models for linked peptide (see MixDB for a description of the general framework of scoring function and learning the parameters).  It extends MixDB scoring models by introducing different models for linked fragments (see above) vs. unlinked fragments.  


MXDBSumo - This class is the main entry point to the Specialize search tool.  It contain various methods to setup the search and search parameter for the search and perform post-search function such as formatting and printing out outputs etc...


