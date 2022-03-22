Welcome to the DELTA-Toolkit wiki!

# Requesting a copy of DELTA toolkit

Please send an email to **you.li at hitgen.com** with the following information to request a copy of the toolkit. Failed to include the correct information may lead to delayed response.

An example email should be like...

Subject: **[DELTA] Requesting a copy of DELTA toolkit.**

Body:

Name: XXXX

Company/Institute：XXXXXX

Or click the link below for the email template: 
<a href="mailto:you.li@hitgen.com?subject=[DELTA]%20Requesting%20a%20copy%20of%20DELTA%20toolkit.&body=Name:%0d%0aCompany/Institute">Requesting for a copy of DELTA toolkit</a>

# DELTA toolkit installation and prerequisite
## List of dependencies
* [cutadapt](https://cutadapt.readthedocs.io/en/stable/)
* [java jdk (or jre) v1.8 or above](https://www.oracle.com/java/technologies/downloads/)
* [R (with ggplot2, gridExtra and reshape2)](https://www.r-project.org/)
* [samtools](http://www.htslib.org/)

### Install cutadapt via pip
> $	pip install --user --upgrade cutadapt

### Install java JDK1.8 
Use the following command with caution. You may want to customize the installation.
> $	yum install java-1.8.0-openjdk* -y

### Install R version 3.4.1 or higher
> $	yum install epel-release \
> $	yum install R

### in R, install the following packages:
>	install.packages("ggplot2"); \
>	install.packages("gridExtra"); \
>	install.packages("reshape2");

### Install samtools
> $	wget https://github.com/samtools/samtools/releases/download/1.9/samtools-1.9.tar.bz2 \
> $	tar jxf samtools-1.9.tar.bz2 \
> $	cd samtools-1.9/ \
> $	./configure --prefix=/where/to/install \
> $	make \
> $	make install \
> $	export PATH=/where/to/install/bin:$PATH

make sure when you type "samtools", the description of the tool is shown in the terminal.

## Deploy DEL_AnalysisToolkit_NAR.jar
**DEL_AnalysisToolkit_NAR.jar** is a compiled executable jar file that requires no installation. Simply put the jar file in your local directory and invoke the toolkit by using the following command:
> $	java -jar /path/to/your/DEL_AnalysisToolkit_NAR.jar

# User manual
DEL Analysis Toolkit (DEL_AnalysisToolkit_NAR.jar) is an integrated Java package for DEL data analysis. Modules included in the toolkit can be viewed using the following command:



# FAQs (or report a bug)
Please check the [issue](https://github.com/LiYouBioinfo/DELTA-Toolkit/issues) page before posting. 