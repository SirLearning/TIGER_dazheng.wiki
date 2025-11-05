## Overview
Whole-genome shotgun sequencing (WGS) data are being generated rapidly for all species. High coverage sequencing data for thousands to hundreds of thousands of individuals are flooding into science communities, posing a real challenge to process and utilize the large data set efficiently. FastCall3 is a superfast variant calling and genotyping software for WGS data, which was designed to replace the combination of [FastCall](https://github.com/PlantGeneticsLab/TIGER/wiki/FastCall) and [HapScanner](https://github.com/PlantGeneticsLab/TIGER/wiki/HapScanner). FastCall3 is optimized for easy data management and high speed. It works for species with disomic inheritance, e.g. diploid species or allopolyploid species, including both inbreds and outcrossers.

FastCall3 has 5 modules,

1. **disc**. This module is used to discover genetic variations for each individual.
2. **blib**. This module builds a genetic variation library based on the variations from all individuals.
3. **vlib**. This module is to view the genetic variation library, converting the library file from binary format to human readable format. Module vlib is optional in FastCall3.
4. **clib**. This module is used to customize the genetic variation library by selecting a subset of variations from an existing library file. Module clib is optional in FastCall3.
5. **scan**. This module is used to genotype all individuals based on a provided genetic variation library.
  
## Prerequisites

Java 17

https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html

Samtools

https://www.htslib.org/

Note: The current version of FastCall 3 was tested based on samtools-1.21. It is recommanded to install samtools-1.21. The results of FastCall 3 are not guaranteed if other version of samtools are used.

## Usage
FastCall3 has 5 modules, which is described in the overview.

For **disc**, the options of are listed below.
```
-app &ensp;&nbsp; App name.

-mod &ensp; Module name of FastCall 2.

-a &ensp;&ensp;&ensp;&ensp; Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labled as numbers (1,2,3,4,5...). It is recommanded to use reference chromosome while perform variation discovery for each chromosome because loading reference genome would be much faster.

-b &ensp;&ensp;&ensp;&ensp; The taxaBamMap file contains information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder. The template of the taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/taxaBamMap.txt).

-c &ensp;&ensp;&ensp;&ensp; The switch of base alignment quality (BAQ) computaiton, 0 is diabled and 1 is enbabled. It is 0 by default.

-d &ensp;&ensp;&ensp;&ensp; Minimum mapping quality (MQ) for an alignment to be used for variation calling. It is 30 by default.

-e &ensp;&ensp;&ensp;&ensp; Minimum base quality (BQ) for a base to be used for variation calling. It is 20 by default.

-f &ensp;&ensp;&ensp;&ensp;&nbsp; Minimum read depth count (MDC) for variation calling, meaning that sites with depth lower than the minimum will not be taken into account for variation discovery. It is 2 by default.

-g &ensp;&ensp;&ensp;&ensp; Minimum read depth ratio (MiDR) for variation calling, meaning that sites with depth lower than the MiDR of the individual sequencing coverage will not be considered for variation discovery. It is 0.2 by default.

-h &ensp;&ensp;&ensp;&ensp; Maximum read depth ratio (MaDR) for variation calling, meaning that sites with depth higher than the MaDR of the individual sequencing coverage will not be considered for variation discovery. It is 3 by default.

-i &ensp;&ensp;&ensp;&ensp;&nbsp; Homozygous ratio (HoR) for variation calling, meaning that the depth of alternative allele is greater than HoR are considered to homozygous. It is 0.8 by default.

-j &ensp;&ensp;&ensp;&ensp;&nbsp; Heterozygous ratio (HeR) for variation calling, meaning that the depth of alternative allele is greater than HeR and less than (1-HeR) are considered to be hets. It is 0.35 by default.

-k &ensp;&ensp;&ensp;&ensp; Third allele depth ratio (TDR) for variation calling. If the depth of the third allele is greater than TDR by the individual coverage, the site will be ignored. Otherwise, the third allele will be considered as sequencing error. It is 0.2 by default.

-l &ensp;&ensp;&ensp;&ensp;&nbsp; Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-m &ensp;&ensp;&ensp;&nbsp; Number of threads (taxa number to be processed at the same time). It is 32 by default.

-n &ensp;&ensp;&ensp;&ensp; Individual genotype output directory.

-o &ensp;&ensp;&ensp;&ensp; The path of samtools.	
```

Here is an example of running module disc of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall2 -mod disc -a chr001.fa -b taxaBamMap.txt -c 0 -d 30 -e 20 -f 2 -g 0.2 -h 3 -i 0.8 -j 0.35 -k 0.2 -l 1 -m 32 -n /ing -o /usr/local/bin/samtools > log.txt &`

<br/>



For **blib**, the options of are listed below.

```
-app &ensp;&nbsp; App name.

-mod &ensp; Module name of FastCall 2.

-a &ensp;&ensp;&ensp;&ensp; Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labelled as numbers (1,2,3,4,5...).

-b &ensp;&ensp;&ensp;&ensp; Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-c &ensp;&ensp;&ensp;&ensp; Minor allele occurrence threshold, representing the minimum number of taxa where the minor allele exist. It is 2 by default.

-d &ensp;&ensp;&ensp;&ensp; Number of threads (taxa number to be processed at the same time). It is 32 by default.;

-e &ensp;&ensp;&ensp;&ensp; Individual genotype directory.

-f &ensp;&ensp;&ensp;&ensp;&nbsp; Variation library directory.
```

<br/>

Here is an example of running module blib of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall2 -mod blib -a chr001.fa -b 1 -c 2 -d 32 -e /ing -f /vLib > log.txt &`

<br/>



For **vlib**, the options of are listed below.

```
-app &ensp;&nbsp; App name.

-mod &ensp; Module name of FastCall 2.

-a &ensp;&ensp;&ensp;&ensp; The input genetic variation library file in binary format.

-b &ensp;&ensp;&ensp;&ensp; The output genetic variation library file in text format.
```

<br/>

Here is an example of running module vlib of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall2 -mod blib -a input.lib.gz -b output.lib.txt > log.txt &`

<br/>



For **clib**, the options of are listed below.

```
-app &ensp;&nbsp; App name.

-mod &ensp; Module name of FastCall3.

-a &ensp;&ensp;&ensp;&ensp; The input genetic variation library file in binary format.

-b &ensp;&ensp;&ensp;&ensp; The user provided file with custom positions. The template of the custom position file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/CustomPosition.txt).

-c &ensp;&ensp;&ensp;&ensp; The output custom genetic variation library file.
```

<br/>

Here is an example of running module clib of FastCall3 from command line,

`java -Xmx 100 g -jar TIGER. Jar -app FastCall3 -mod clib -a input. Lib. Gz -b custom_positions. Txt -c output_subset. Lib. Gz > log. Txt &`

<br/>



For **scan**, the options of are listed below.

```
-app &ensp;&nbsp; App name.

-mod &ensp; Module name of FastCall 2.

-a &ensp;&ensp;&ensp;&ensp; Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labelled as numbers (1,2,3,4,5...). It is recommended to use reference chromosome while perform genotyping for each chromosome because loading reference genome would be much faster.

-b &ensp;&ensp;&ensp;&ensp; The taxaBamMap file contains information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder. The template of the taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/taxaBamMap.txt).

-c &ensp;&ensp;&ensp;&ensp; The genetic variation library file, which is from step 2.

-d &ensp;&ensp;&ensp;&ensp; Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1, Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-e &ensp;&ensp;&ensp;&ensp; The switch of base alignment quality (BAQ) computaiton, 0 is diabled and 1 is enbabled. It is 0 by default.

-f &ensp;&ensp;&ensp;&ensp;&nbsp; Minimum mapping quality (MQ) for an alignment to be used for genotyping. It is 30 by default.

-g &ensp;&ensp;&ensp;&ensp; Minimum base quality (BQ) for a base to be used for genotyping. It is 20 by default.

-h &ensp;&ensp;&ensp;&ensp; Combined error rate of sequencing and misalignment. Heterozygous read mapping are more likely to be genotyped as homozygote when the combined error rate is high.

-i &ensp;&ensp;&ensp;&ensp;&nbsp; The path of samtools.

-j &ensp;&ensp;&ensp;&ensp;&nbsp; Number of threads. It is 32 by default.

-k &ensp;&ensp;&ensp;&ensp; The directory of VCF output.
```

<br/>

Here is an example of running module scan of FastCall3 from command line,

`java -Xmx100g -jar TIGER.jar -app FastCall2 -mod scan -a chr001.fa -b taxaBamMap.txt -c /vLib/1.lib.gz -d 1 -e 0 -f 30 -g 20 -h 0.05 -i /usr/local/bin/samtools -j 32 -k /gen > log.txt &`

<br/>

## Author

Fei Lu

flu@genetics.ac.cn ; dr.lufei@gmail.com

https://plantgeneticslab.github.io/home/

## Citation

Coming soon...

