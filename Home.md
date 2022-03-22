Welcome to the DELTA-Toolkit wiki!

# Requesting a copy of DELTA toolkit

Please send an email to you.li at hitgen.com with the following information to request a copy of the toolkit. Failed to include the correct information may lead to delayed response.

An example email should be like...

Subject: **[DELTA] Requesting a copy of DELTA toolkit.**

Body:

Name: XXXX

Company/Institute：XXXXXX

Or click the link below for the email template: 
<a href="mailto:you.li@hitgen.com?subject=[DELTA]%20Requesting%20a%20copy%20of%20DELTA%20toolkit.&body=Name:%0d%0aCompany/Institute">Requesting for a copy of DELTA toolkit</a>

# DELTA toolkit installation and prerequisite
list of dependencies
* cutadapt
* java jdk (or jre) v1.8 or above
* R (with ggplot2, gridExtra and reshape2)
* samtools

Install cutadapt via pip
> $	curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
> $	python get-pip.py
> $	pip install --user --upgrade cutadapt

Install java JDK1.8 (Use the following command with caution. You may want to customize the installation.)
$	yum install java-1.8.0-openjdk* -y


Install R version 3.4.1 or higher
$	yum install epel-release
$	yum install R

in R, install the following packages:
# "ggplot" as the package name was working fine. However, it seems to be replaced with ggplot2 in the latest repository
>	install.packages("ggplot2");
>	install.packages("gridExtra");
>	install.packages("reshape2");

Install samtools
$	# change dir to the dir where you usually put those softwares
$	wget https://github.com/samtools/samtools/releases/download/1.9/samtools-1.9.tar.bz2
$	tar jxf samtools-1.9.tar.bz2
$	cd samtools-1.9/
$	./configure --prefix=/where/to/install
$	make
$	make install
$	export PATH=/where/to/install/bin:$PATH

make sure when you type "samtools", the description of the tool is shown in the terminal.

# User manual
# FAQs (or report a bug)
Please check the issue page before posting. https://github.com/LiYouBioinfo/DELTA-Toolkit/issues