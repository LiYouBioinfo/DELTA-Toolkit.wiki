Welcome to the DELTA toolkit wiki!

# Note
Please note that DELTA toolkit is only compatible for analyzing HitGen DNA-encoded libraries. Other designs with different codon arrangement/length are not extensively tested and thus may not be compatible.

### HitGen's OpenDEL&reg; product is directly compatible with the DELTA toolkit
**HitGen offers self-serve product named OpenDEL&reg;. Learn more about the OpenDEL&reg; product by clicking [this link](https://www.hitgen.com/en/capabilities-details-21.html).**
<img src="https://raw.githubusercontent.com/LiYouBioinfo/DELTA-Toolkit/main/OpenDEL.png" width="800" />

### HitGen DEL DNA tag design
HitGen DEL DNA tag consists of an upstream and downstream conserved region (for downstream PCR and sequencing prep) and a coding region. Below is an example of a 3-cycle DEL, with cycle-1, cycle-2, and cycle-3 codons represented in red, green and blue, respectively. The library codon is ligated after cycle-3 codon. A single stranded Unique Molecule Identifier region is also included. The overhang region (2 bp) that connects the codons are omitted here.
<img src="https://raw.githubusercontent.com/LiYouBioinfo/DELTA-Toolkit/main/HitGenDEL_tag.PNG" width="800" />

### HitGen DEL structure file specification
Below is an example of a HitGen DEL structure file needed for the data analysis. It is a 3-cycle DEL with a size of (3x2x2) molecules saved in a tab-delimited text file. Please note that in the last cycle, each two codons encode a same building block, therefore, there hits_index column are the same (even though their R_coordinate [codon index] are different).
|R_coordinate|hits_index|0|libraryCodonID|CGTAAGCTA|DEL0001|Markush|conserved column|similarity coordinate|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1|1|1|SMILES|CGATTCAGTCGA|BB1-1|SMILES|-|3|
|2|2|1|SMILES|AGGCAAGACAT|BB1-2|SMILES|-|1|
|3|3|1|SMILES|TAGGCTCATCT|BB1-3|SMILES|-|2|
|1|1|2|SMILES|GAGACAATCCA|BB2-1|SMILES|-|1|
|2|2|2|SMILES|CATCGCATAGA|BB2-2|SMILES|-|2|
|1|1|3|SMILES|CGCTTATCACG|BB3-1|SMILES|-|2|
|2|1|3|SMILES|AAGTGTTCTCG|BB3-1|SMILES|-|2|
|3|2|3|SMILES|GGATGGCAATA|BB3-2|SMILES|-|1|
|4|2|3|SMILES|GGACGGAACTT|BB3-2|SMILES|-|1|

# DEL data analysis workflow 
A detailed description about the data analysis workflow and algorithms behind the toolkit, can be found in the supplementary data ([link](https://academic.oup.com/nar/advance-article/doi/10.1093/nar/gkac173/6548408#340466457)) section of the published manuscript (doi: 10.1093/nar/gkac173).

The DEL selection data can be proceed using the following modules in a linear fashion for each sample (builder -> cutadapt -> decoder -> molcal -> polyo -> grouping -> scenario -> dwcube -> dwcut -> dwdist), or be processed in a parallel-fashion using wrapper script (prep -> project -> runScenario.sh). 

### Process the selection data using wrapper scripts (much easier to use)
[run as an integrated pipeline](https://github.com/LiYouBioinfo/DELTA-Toolkit/wiki/run-as-an-integrated-pipeline)

### Process the selection data individually

See below for an overview of the complete workflow.

![DEL data analysis workflow](https://raw.githubusercontent.com/LiYouBioinfo/DELTA-Toolkit/main/DELTA_toolkit.workflow.png)

# Package overview 

DEL Analysis Toolkit (DEL_AnalysisToolkit_NAR.jar) is an integrated Java package for DEL data analysis. Modules included in the toolkit can be viewed using the following command:

```
$ java -jar DEL_AnalysisToolkit_NAR.jar
[HitGen]  DELTA toolkit for DNA-Encoded library data analysis.

Version Number: NAR version V1.30
Usage:    java -jar DEL_AnalysisToolkit.jar <command> [options]

Author:   You Li (Lynn)
Contact:  you.li@hitgen.com; liyoubioinfo@foxmail.com

Commands:

  -- Project related
     Prep            prepare DEL analysis
     project         run project Wrapper

  -- Individuel steps
     Builder         create DEL reference files.
     CutAdapt        cutAdapter wrapper
     Decoder         decode fastq files into BAM
     MolCal          Analyze BAM to calculate molecules
     PolyO           calculate PolyO score
     grouping        grouping samples into groups
     scenario        Scenario Analyzer
     dwcube          generate DataWarrior files for DELs
     dwdist          generate DataWarrior files for PolyO distribution and Reads distribution
     dwcut           reduce the size of the DataWarrior files

  -- New illustration pipeline
     filter          set filters and extract significant features
     extract         extract all compounds on significant features
     merge           merge sequenceCountOnFeature.csv files across samples
     conc            concatenate enumerated features and featureCpds files into one file

  -- Optional methods
   - OpenDEL related
     convopendel     Convert the library structure files from OpenDEL kit to DELTA toolkit compatible version.
   - Kmer profile analysis
     bfeature        A wrapper script that process UMI profiling for all samples
     noiseumi        Analysis UMI region from noise background.
     kmerfreq        K-mer frequency analyzer
   - DNA binding feature identification
     consensus       Obtain consensus sequences for enriched features
     motif           Identify DNA binding motifs
     motifalign      Align a list of sequences with a list of motifs

  -- Background QC related
     bgtool          background codon counter
     Prep_BG         prepare background QC
     project_BG      run project background sequencing Wrapper
```

Command line options for individual modules can be viewed using the following command:

```
$ java -jar DEL_AnalysisToolkit_NAR.jar [module_name] -help
```

