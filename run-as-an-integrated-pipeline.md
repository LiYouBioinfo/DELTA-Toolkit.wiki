# Preparing the input files

### Prepare sample files

The FastQ samples (*.fastq) for each DEL sample should be put inside each folder. A file that lists the **[S]**ample ID, sample **[P]**ath, and sample **[A]**bbreviation should be created in a tab-delimited text file (namely spa file). An example is shown below...

```
$ cat demo.spapb
Sample1   /path/to/sample1/fastq/   S1
Sample2   /path/to/sample2/fastq/   S2
Sample3   /path/to/sample3/fastq/   S3
```

### Prepare DEL structure files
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
$ cat /path/to/sample1/fastq/librarylist.txt
0
0
0
0
```

Please note that the number of lines these two files has to match with each other.



# Run prep module
# Run project module
# Run runScenario.sh