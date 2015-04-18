MXDB Intro
MXDB is a tool use for searching cross-linked peptide.  This package is also in the MXDB_PTM project folder. It combines features from both MixDB (by adding the linked fragment scoring models) and Specialize (by adding the two-pass search procedure to efficiently searching for a pair of linked peptide matches).  Important classes are described below:

MXDBSearch - This is the main entry point to the MXDB search algorithm.  It contain various methods to parse input parameters from the user and formatting the output.  Basically all the basic components are already described in [MixDB](https://github.com/bugouzhi/workspace/wiki/MixDB) and [Specialize](https://github.com/bugouzhi/workspace/wiki/Specialize) packages.  MXDBSearch mainly contain methods that stitch them together

