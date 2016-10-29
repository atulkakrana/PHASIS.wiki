## collapser: Summarizes the libraries-specific results to a non-overlapping genome- or transcriptome-level set

`phaser` can be used to generate PHAS output files for tens to hundreds of sRNA libraries, but a user might be interested in set of phased-loci from a specific group of libraries. To address this, `collapser` does three jobs:

**a.)** summarizes the results for set of libraries, and provides additional information required to filter out false positives  along with the library-specific siRNAs abundances

**b.)** collapses the redundant loci from multiple libraries to a non-redundant genome or transcriptome level set

**c.)** computes precise start and stop coordinates of phasing for each loci using data from multiple libraries which is imperative for detection of their miRNA triggers.

###**Usage**
**1**. Copy the `collapser` binary to the folder which contains phaser results folder

**2**. Run collapser `python3 collapser -pval <p-value cutoff> -dir <phased results folder>`

**3**. Results will be placed in *collapsed* folder   

###**Output**
**1**. `*.collapsed.txt`: A non-redundant list of PHAS loci for given genome or transcriptome.

**2**. `*.summary.txt`: Summary of non-redundant PHAS, containing library-specific abundances of phasIRNAs and other information for quality filtering.

**3.**`*.phasi.csv*`: A comma-separated file containing phasiRNAs sequences in first column and additional PHAS-specific information for quality filtering. The CSV file can be filtered on quality parameters to get a confident set of phasiRNAs.

**Quality Parameters**

`bestLib`:  sRNA library name which has longest PHAS length i.e. maximum cycles of phasiRNAs detected.     
`bestKVal`: The maximum and uninterrupted cycle of phasiRNAs detected for specific PHAS locus.  PHAS locus with >= 6 cycles can be considered as a true PHAS locus.    
`phasiDominance`: Ratio of phasiRNAs abundances against total siRNAs from specific PHAS locus. A high ratio (~0.75) is expected from a true PHAS locus.    
`MaxTagRatio`: Ratio of most abundant siRNA against all the phasiRNAs from specific PHAS locus. A higher ratio would indicate that PHAS locus could be a lineage or species-specific miRNA.   
`totalPHASAbundance`: Sum of the abundances of phasiRNAs.    

**Note**
Authors recommend using a robust p-value cutoff like 1e-05 or less. If user executes `collapser` without the `-pval` switch, then a default *p-value* of 1e-05 is used. `collapser` can be executed without `-pval` switch by running command: `python3 collapser -dir <phased results folder>`
