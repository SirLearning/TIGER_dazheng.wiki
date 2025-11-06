## Overview

In this version 3 update, FastCall achieves faster execution speed, enhanced stability, and a streamlined workflow by removing the redundant function for recording indels. The usage and command-line parameters remain unchanged from [FastCall2](https://github.com/PlantGeneticsLab/TIGER/wiki/FastCall-2) to ensure backward compatibility. The core improvement in FastCall3 lies in the calling process, which now focuses exclusively on variant sites themselves, omitting additional sequence information for indels. This shift to a unified, binary storage format for variants enables FastCall3 to rapidly screen variations in diverse data types, such as RNA-seq or ultra-low-coverage WGS data.

FastCall3 has 5 modules,

1. **disc**. This module is used to discover genetic variations for each individual.
2. **blib**. This module builds a genetic variation library based on the variations from all individuals.
3. **vlib**. This module is to view the genetic variation library, converting the library file from binary format to human readable format. Module vlib is optional in FastCall3.
4. **clib**. This module is used to customize the genetic variation library by selecting a subset of variations from an existing library file. Module clib is optional in FastCall3.
5. **scan**. This module is used to genotype all individuals based on a provided genetic variation library.

## Prerequisites

Java 8-17

- FastCall3 is compatible with Java versions 8 through 17. Later versions may function but could trigger warnings from dependency packages.
- [download](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)

Samtools $>=$ 1.21

- Version 1.21 or above is recommended. Our tests show samtools-1.21 provides an approximate 20% speedup compared to version 1.18.
- [download](https://www.htslib.org/)

## Usage

FastCall3 has 5 modules, which is described in the overview.

For **disc**, the options of are listed below.
```
-app	App name

-mod	Module name of FastCall3

-a		Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labeled as numbers (1,2,3,4,5...). It is recommended to use reference chromosome while perform variation discovery for each chromosome because loading reference genome would be much faster

-b		The taxaBamMap file contains information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder.

-c		The switch of base alignment quality (BAQ) computation, 0 is disabled and 1 is enabled. 
		(0 by default)

-d		Minimum mapping quality (MQ) for an alignment to be used for variation calling. 
		(30 by default)

-e		Minimum base quality (BQ) for a base to be used for variation calling. 
		(20 by default)

-f		Minimum read depth count (MDC) for variation calling, meaning that sites with depth lower than the minimum will not be taken into account for variation discovery. 
		(2 by default)

-g		Minimum read depth ratio (MiDR) for variation calling, meaning that sites with depth lower than the MiDR of the individual sequencing coverage will not be considered for variation discovery. 
		(0.2 by default)

-h		Maximum read depth ratio (MaDR) for variation calling, meaning that sites with depth higher than the MaDR of the individual sequencing coverage will not be considered for variation discovery. 
		(3 by default)

-i		Homozygous ratio (HoR) for variation calling, meaning that the depth of alternative allele is greater than HoR are considered to homozygous. 
		(0.8 by default)

-j		Heterozygous ratio (HeR) for variation calling, meaning that the depth of alternative allele is greater than HeR and less than (1-HeR) are considered to be hets. 
		(0.35 by default)

-k		Third allele depth ratio (TDR) for variation calling. If the depth of the third allele is greater than TDR by the individual coverage, the site will be ignored. Otherwise, the third allele will be considered as sequencing error. 
		(0.2 by default)

-l		Chromosome or region on which genotyping will be performed. 
		(e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000)

-m		Number of threads (taxa number to be processed at the same time). 
		(32 by default)

-n		Individual genotype output directory.

-o		The path of samtools.	
```
The template of the taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/FastCall3/taxaBamMap.txt)

Here is an example of running module disc of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall3 -mod disc -a chr001.fa -b taxaBamMap.txt -c 0 -d 30 -e 20 -f 2 -g 0.2 -h 3 -i 0.8 -j 0.35 -k 0.2 -l 1 -m 32 -n /ing -o /usr/local/bin/samtools > log.txt &`

<br/>
<hr/>

For **blib**, the options of are listed below.
```
-app	App name.

-mod	Module name of FastCall3.

-a		Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labeled as numbers (1,2,3,4,5...).

-b		Chromosome or region on which genotyping will be performed
		(e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-c		Minor allele occurrence threshold, representing the minimum number of taxa where the minor allele exist. 
		(2 by default)

-d		Number of threads (taxa number to be processed at the same time). 
		(32 by default)

-e		Individual genotype directory.

-f		Variation library directory.
```

Here is an example of running module blib of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall3 -mod blib -a chr001.fa -b 1 -c 2 -d 32 -e /ing -f /vLib > log.txt &`

<br/>
<hr/>

For **vlib**, the options of are listed below.
```
-app	App name.

-mod	Module name of FastCall3.

-a		The input genetic variation library file in binary format.

-b		The output genetic variation library file in text format.
```

Here is an example of running module vlib of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall3 -mod vlib -a input.lib.gz -b output.lib.txt > log.txt &`

<br/>
<hr/>

For **clib**, the options of are listed below.
```
-app	App name.

-mod	Module name of FastCall3.

-a		The input genetic variation library file in binary format.

-b		The user provided file with custom positions.

-c		The output custom genetic variation library file.
```
The template of the custom position file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/FastCall3/CustomPosition.txt).

Here is an example of running module clib of FastCall3 from command line,

`java -Xmx 100 g -jar TIGER. Jar -app FastCall3 -mod clib -a input. Lib. Gz -b custom_positions. Txt -c output_subset. Lib. Gz > log. Txt &`

<br/>
<hr/>

For **scan**, the options of are listed below.

```
-app	App name.

-mod	Module name of FastCall3.

-a		Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labeled as numbers (1,2,3,4,5...). It is recommended to use reference chromosome while perform genotyping for each chromosome because loading reference genome would be much faster.

-b		The taxaBamMap file contains information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder.

-c		The genetic variation library file, which is from step 2.

-d		Chromosome or region on which genotyping will be performed.
		(e.g. chromosome 1 is designated as 1, Region 1bp to 100000bp on chromosome 1 is 1:1,100000)

-e		The switch of base alignment quality (BAQ) computation, 0 is disabled and 1 is enabled. 
		(0 by default)

-f		Minimum mapping quality (MQ) for an alignment to be used for genotyping. 
		(30 by default)

-g		Minimum base quality (BQ) for a base to be used for genotyping. 
		(20 by default)

-h		Combined error rate of sequencing and misalignment. Heterozygous read mapping are more likely to be genotyped as homozygote when the combined error rate is high.

-i		The path of samtools.

-j		Number of threads. 
		(32 by default)

-k		The directory of VCF output.
```
The template of the taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/FastCall3/taxaBamMap.txt).

Here is an example of running module scan of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall3 -mod scan -a chr001.fa -b taxaBamMap.txt -c /vLib/1.lib.gz -d 1 -e 0 -f 30 -g 20 -h 0.05 -i /usr/local/bin/samtools -j 32 -k /gen > log.txt &`

<br/>

## Author

Fei Lu

flu@genetics.ac.cn ; dr.lufei@gmail.com

Da Zheng

zhengda@genetics.ac.cn

https://plantgeneticslab.github.io/home/

## Citation

Coming soon...

