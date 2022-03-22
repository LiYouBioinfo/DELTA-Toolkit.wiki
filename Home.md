Welcome to the DELTA toolkit wiki!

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

# The workflow for 
![DEL data analysis workflow](https://raw.githubusercontent.com/LiYouBioinfo/DELTA-Toolkit/main/DELTA_toolkit.workflow.png)