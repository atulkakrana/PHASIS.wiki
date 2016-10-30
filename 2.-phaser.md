## phaser: Identifies library-specific phased-loci 

`phaser` identifies the phased sRNA clusters using the phasTER-core scripts.  It uses a parallelized algorithm to reduce run time and works at both genome and transcriptome level.

###**Usage**

1. Copy the `phaser` binary and settings file `phaser.set` to a new folder or some existing analysis folder along with your sRNA libraries
2. Provide required information via the settings file  `phaser.set`. These settings are described below
3. Execute `phaser` from command line: `python3 phaser`
4. A successful run will create a new results folder with its name encoding information of time the analysis was started - `phased_month_day_hour_seconds`

###**Output**
The result folder contains library-specific files of two different types:
a) `*.list`  - List of phased coordinates identified at different *p-value* cutoffs and 
b) `*.clust` - Cluster files corresponding to different *p-values* and containing information on siRNA for each of these loci. 

###**phaser settings**
Here is an example of settings file:

```
<<< Mandatory Settings, value in text>>>
@runType    	= Y
@reference  	= /home/kakrana/99.genomes/rice.msu.7/test.fa
@index 			= 
@userLibs 		= 2599_chopped.txt,2600_chopped.txt
@libFormat 		= T					
@phase          = 24
```

**Description**

`@runType` - This is to differentiate and to specify the type of reference sequence provided by the user i.e. whole genome or transcriptome/scaffolds. Accepted values are `Y` when reference FASTA is whole genome or  `N` if reference is transcriptome or scaffold FASTA file.

`@reference` - A full path to the reference FASTA file. This will be used to make Bowtie index, if not provided in `@index` parameter, and will be used to rename some output files.

`@userLibs` - sRNA library filenames, provided as a comma separated list. Since, library names are used by `phaser` to name the output files, and other downstream scripts to pick up the result files, users are advised to provide simple names to their sRNA libraries i.e. no special characters.

`@libFormat` - File format for sRNA sequencing library. In present version on tag-count format is supported. Accepted value is `T`. Please see *tally* (http://wwwdev.ebi.ac.uk/enright-dev/kraken/reaper/src/reaper-latest/doc/tally.html) to convert your FASTA file to tag-count. Instructions on how to install *tally* could be found here: https://github.com/atulkakrana/helper.github#install-prerequisites

`@phase` - Periodicity of phased siRNA clusters. Accepted values are `21` or `22` or `24`.

`@index` - A full path to the Bowtie index of your reference FASTA. If not provided i.e. left blank, then index will be prepared in first run, and will be reused by the subsequent `phaser` runs, until value of `@reference` parameter is changed or reference FASTA file is modified by the user. If index is provided then the `phaser` run will take much less time. 