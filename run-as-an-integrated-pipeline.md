Users are recommended to process their data using this three-step command lines to avoid tedious process of providing input/output information for each module. 

# Preparing the input files

### Prepare sample files

The FastQ samples (*.fastq) for each DEL sample should be put inside each folder. A file that lists the [**S**]ample ID, sample [**P**]ath, and sample [**A**]bbreviation should be created in a tab-delimited text file (namely spa file). An example is shown below...

```
$ cat demo.spapb
Sample1   /path/to/sample1/fastq/   S1
Sample2   /path/to/sample2/fastq/   S2
Sample3   /path/to/sample3/fastq/   S3
```

### Prepare DEL structure files

#### For OpenDEL Users Only
The DEL structure files that come with the OpenDEL kit is not directly compatible with DELTA toolkit. Therefore, a script that converts the files to DELTA toolkit compatible version is included.  Prepare a text file that contains the full paths of all OpenDEL structure files. Run **convopendel** module with the following command.
```
$ java -jar DEL_AnalysisToolkit_NAR.jar convopendel
usage: convopendel [-f <arg>] [-help] [-outdir <arg>]
 -f <arg>        The file list of all OpenDEL structure files.
 -help           print this message
 -outdir <arg>   The name of the output folder.
```

Specify the text file to -f option and the name of an output directory to -outdir option. After running this command, the output directory will contain all compatible DEL structure files for DELTA toolkit, along with the librarylist.txt and librarylist.expID.txt. Users need to copy these two files to one of the sample fastq file directory. See the following section for more details.

#### Prepare the DEL structure files manually

Prepare two files inside one of the fastq folders (e.g., /path/to/sample1/fastq/) that contain the list of DEL structure files (preferrably the absolute path). For more information about the DEL structure file, please refer to this [section](https://github.com/LiYouBioinfo/DELTA-Toolkit/wiki#hitgen-del-structure-file-specification).

An example file for that is...
```
$ cat /path/to/sample1/fastq/librarylist.txt
/path/to/DEL0001.txt
/path/to/DEL0002.txt
/path/to/DEL0003.txt
/path/to/DEL0004.txt
```

and another file indicating the use of batch codons (default off, as shown below).
```
$ cat /path/to/sample1/fastq/librarylist.expID.txt
0
0
0
0
```

Please note that the number of lines these two files has to match with each other.

# Run prep module

**prep** module takes the *.spa file as an input. It searches for librarylist.txt and librarylist.expID.txt in all folders listed in the *.spa file. The manual is shown below.
```
$ java -jar DEL_AnalysisToolkit_NAR.jar prep -help
usage: prep [-f <arg>] [-help] [-o <arg>] [-s <arg>] [-x <arg>]
 -f <arg>   filelist for all samples
 -help      print this message
 -o <arg>   project default output directory
 -s <arg>   screenID
 -x <arg>   multipliers for multithreads
```

To run prep, simply specify -f, -o, and -s options. It then prepares all folders and files needed for the **project** module.
```
$ java -jar DEL_AnalysisToolkit_NAR.jar prep -f demo.spapb -o ./ -s demo
[2022/03/22 12:33:16]   Project default directory has been set to ./demo_2022032212
[2022/03/22 12:33:16]   Preparing data analysis files
```

# Run project module
**project** module takes the project path as the input, and run the sequence analysis and feature identification for all samples in-parallel. The project path is indicated as the standard output after submitting the prep command (i.e., \"[2022/03/22 12:33:16]   **Project default directory has been set to _./demo_2022032212_**\")

```
$ java -jar DEL_AnalysisToolkit_NAR.jar project -proj demo_2022032212/
[2022/03/22 16:34:30]   Writing all downstream commands into demo_2022032212/Analysis/ProjectSummary_202203221201/runScenario.sh
[2022/03/22 16:34:30]   Running Builder.
[2022/03/22 16:34:30]   Reading library files.
[2022/03/22 16:34:30]   Building index.
[2022/03/22 16:34:48]   Writing index to disk.  
[2022/03/22 16:35:09]   Job done with ErrorCode=0
[2022/03/22 16:35:58]   ----1R
[2022/03/22 16:35:58]   ----1D
[2022/03/22 16:36:05]   1R--1D
[2022/03/22 16:36:05]   1D--1D
[2022/03/22 16:36:15]   1D1R1D
[2022/03/22 16:36:15]   1D1D1D
[2022/03/22 16:37:39]   1D1D2R
[2022/03/22 16:37:39]   1D1D2D
[2022/03/22 16:38:03]   2R1D2D
[2022/03/22 16:38:03]   2D1D2D
[2022/03/22 16:38:18]   2D2R2D
[2022/03/22 16:38:18]   2D2D2D
[2022/03/22 16:38:46]   2D2D3R
[2022/03/22 16:38:46]   2D2D3D
[2022/03/22 16:39:06]   3R2D3D
[2022/03/22 16:39:06]   3D2D3D
[2022/03/22 16:39:31]   3D3R3D
[2022/03/22 16:39:31]   3D3D3D
[2022/03/22 16:39:31]   Running PolyO calculator
[2022/03/22 16:39:39]   Running PolyO calculator done
```

The information given in the standard output indicates the running status for each sample. For example, 
```
[2022/03/22 16:38:03]   2R1D2D
[2022/03/22 16:38:03]   2D1D2D
[2022/03/22 16:38:18]   2D2R2D
```
indicates that on 2022/03/22 16:38:03, one of the sample changed its status so that Sample 1 (changed from **2R**1D2D to **2D**1D2D) is currently running step 2 (decoder), Sample 2 (2D**1D**2D) just finished running step 1 (cutadapt), and Sample 3 (2D1D**2D**) finished running step 2 (decoder). Then on 16:38:18, Sample 2 changed its status from Step 1 to Step 2 (1D -> 2R). The status can be "R" for running, "D" for done, and "T" for terminated with error. 

# Run runScenario.sh

runScenario.sh is created when the **project** module is processed. Users need to indicate the blank control sample for more efficient filtering of matrix binders. This can be down by editing the STEP 1 session in the runScenario.sh file

```
$ vi demo_2022032212/Analysis/ProjectSummary_202203221201/runScenario.sh
###################################
#  _________________________ 
# |                         |
# |    STEP 1 : grouping    |
# |_________________________|
#
#### Grouping command Options #####
##
##      Modify XXXX accordingly. E.g., GST@S3
##               |_____ 
##                     |
##                     |
##                    \|/
##                     v
grouping_ctrl="-ctrl XXXX" ## 
grouping_G="-G S1:S2:S3"
grouping_S="-S /data3/youli_test/DELTA_toolkit_manual/workshop_NAR/demo_2022032212/Analysis/Sample1_out/:/data3/youli_test/DELTA_toolkit_manual/workshop_NAR/demo_2022032212/Analysis/Sample2_out/:/data3/youli_test/DELTA_toolkit_manual/workshop_NAR/demo_2022032212/Analysis/Sample3_out/"
grouping_outdir="-outdir ${projectSummaryRoot}/"
```

Replace "-ctrl XXXX" to "GST@S3", if the S3 sample is the blank control for GST tag. If multiple blank samples were used, users can specify something like **GST@S1,S3**.

To compare the features enriched in different samples, users can prepare a file named scenarios.txt under the **demo_2022032212/Analysis/ProjectSummary_202203221201/** folder with the following information included. This is also indicated in the **runScenario.sh** file...

```
$ less demo_2022032212/Analysis/ProjectSummary_202203221201/runScenario.sh
###################################
#  _________________________ 
# |                         |
# |    STEP 2 : scenario    |
# |_________________________|
#
##### Scenario command Options ####
##
## sic (scenario,inequation,class) option scenarios.txt example (tab delimited): 
## Scenario1    (S1>=4 && S2<=1 && S3<=1) || (S1>=20 && S1/S3>=10 && S1/S2>=10) Competition
## Scenario2    (S1>=4 && S2>=4 && S3<=1) || (S1>=20 && S1/S3>=10 && S2>=20)    Allosteric
## Use the same scenario.txt files as shown under the "STEP 0" section. 
scenario_sic="-sic ${projectSummaryRoot}/scenarios.txt"
scenario_f="-f ${projectSummaryRoot}/demo_PolyO_Distribution.txt" ## default ProjectSummary_XXXXXXXXXX/HGPXXXX_SXXXXXX-X_PolyO_Distribution.txt
scenario_g="-g ${projectSummaryRoot}/Groups/samples_in_group.txt" ## default ProjectSummary_XXXXXXXXXX/Groups/samples_in_group.txt, generated from "grouping" command
```

For this example, we can write the following information into the sic (scenario,inequation,class) file.
```
$ vim demo_2022032212/Analysis/ProjectSummary_202203221201/scenarios.txt
Scenario1       (S1>=4 && S3<=1) || (S1>=10 && S1/S3>=10)       Binder
```
Scenario1 adds a label (scenario1) for any features with a PolyO score (please refer to the NAR paper for more information) >= 4 in the Sample1 but not in Sample 3 (<=1), or if the features are enriched ten times more when compared to the S3. 

Once down, run runScenario.sh file to generate all required files, including DataWarrior files for downstream visualization.
```
$ sh demo_2022032212/Analysis/ProjectSummary_202203221201/runScenario.sh
```