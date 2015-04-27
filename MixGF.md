MixGF Guide
MixGF computes the spectral probability of a pair of peptides match to a spectrum using the generating function approach used in msgfdb, but extending to the two-peptide case.  It is stored in the MS project page as it is one of latest development in the area. Briefly, there are three core classes that are needed for computing mixgf:

1) PRMSpectrum 
This converted a raw spectrum to likelihood score based version of the spectrum using a particular scoring models (see MixDB).  Basically each position in the PRM spectrum is a score that tell you how likely is a peptide with that prefix generates the observed spectrum.  


2) MXGF 
This class operates on the PRMSpectrum and compute three spectral probability (i.e. single, joint and conditional probabilities) that evaluate the statistical significance of peptide/peptide spectrum matches using a dynamic programming approaches.


3a) MXGFe
This class extends the original mixgf models by adding edge scores which further extends the scoring function by awarding consecutive b/y ions in the match and also take into account of mass accuracy in the model.  The actual implementation of the scoring is in the class AccurateMassPRM.  


