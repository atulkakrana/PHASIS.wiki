## ***PHASIS*** suite for phased clusters discovery

version: rc1    
updated: 10/24/2015    
**Note: Wiki refers to a deprecated version and will be updated by 18-Apr-2017**

**PHASIS** is a parallelized toolset for phased siRNAs clusters discovery. It has three user accessible components that enables discovery of phased siRNA loci from tens to hundreds of sRNA libraries, prepares summary of these loci containing library-specific abundances, annotation, comparison of ***PHAS*** summaries between libraries from different treatments or stages or tissues, and finally identifies miRNA triggers of these ***PHAS*** loci. ***PHASIS*** provides several output files and these are described in detail in tool-specific sections. The three ***PHASIS*** components are:

**1.** **phasdetect**: Identifies library-specific phased-loci, prepares and organizes the ancillary data.

**2.** **phasemerge**: Summarizes the libraries-specific results to a non-overlapping genome- or transcriptome-level set, annotates the PHAS loci by matching to genome annotations or transcriptome GTF and facilitates comparison of PHAS summaries.

**3.** **phastrigs**: Identifies miRNAs triggers for ***PHAS*** loci, if PARE data is provided then PARE-supported triggers are reported. 

author: kakrana@udel.edu