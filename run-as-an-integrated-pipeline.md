# Preparing the input files
Prepare two file that contains the list of DEL structure files (preferrably the absolute path). For more information about the DEL structure file, please refer to this [section](https://github.com/LiYouBioinfo/DELTA-Toolkit/wiki#hitgen-del-structure-file-specification).

An example file for that is...
```
$ cat librarylist.txt
/path/to/DEL0001.txt
/path/to/DEL0002.txt
/path/to/DEL0003.txt
/path/to/DEL0004.txt
```

and another file indicating the use of batch codons (default off, as shown below).
```
$ cat librarylist.txt
0
0
0
0
```

Please note that the number of lines these two files has to match with each other.

# Run prep module
# Run project module
# Run runScenario.sh