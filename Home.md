Introduction:
This repository contain several tools to analyze MS/MS spectra.
They are largely separated into two categories:
1) Tools to analyze multiplexed or mixture MS/MS spectra -- spectra that contains more than one peptides. The tools are:
      * M-SPLIT -- a spectral library search method for identifying multiplexed MS/MS spectra
      * MSPLIT-DIA  -- a spectral library search method for identifying multiplexed spectra in DIA data
      * MixDB -- a database search method for identifying multiplexed MS/MS spectra
      * MixGF -- computing statistical significance for Peptide/peptide-spectrum-matches (PPSMs) return by MixDB 
                 (or potentially other database search tools for mixture spectra)
2)  Tools to analyzed MS/MS spectra from linked peptides.  There are two tools:
    Specialize -- a tool for identifying peptides with complex PTMs.  It was originally designed for identifying                    SUMOyldated peptides, but can be train to identify others such as Ubiquitynlated peptides
    MXDB -- a tool for identifying cross-linked peptides.  These can be naturally-occured (e.g. disulfided-bridges peptides) or induced by adding chemical cross-linkers to the sample (e.g. BS3)

