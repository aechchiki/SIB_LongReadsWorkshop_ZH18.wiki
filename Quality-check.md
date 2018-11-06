# Quality check on your reads
*Section: Data [4/5].*

## Why is this important?

For many reasons, most of which are covered [here](https://scilifelab.github.io/courses/assembly/1611/files/Sequence_Quality_Assessment.pdf).

## Why not FastQC? 

If you've done some NGS data before, you might have heard of [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), as quality control tool on fastq files. 

> FastQC aims to provide a simple way to do some quality control checks on raw sequence data coming from high throughput sequencing pipelines. It provides a modular set of analyses which you can use to give a quick impression of whether your data has any problems of which you should be aware before doing any further analysis. 

The reports [look](https://github.com/aechchiki/SIB_LongReadsWorkshop_ZH18/tree/master/html) like this: 

- PacBio, subreads

![pacbiosubreads](https://github.com/aechchiki/SIB_LongReadsWorkshop_ZH18/blob/master/images/subreads.png)

- PacBio, CCS 

![pacbioccs](https://github.com/aechchiki/SIB_LongReadsWorkshop_ZH18/blob/master/images/ccs.png)

- ONT, 2D

![ont2d](https://github.com/aechchiki/SIB_LongReadsWorkshop_ZH18/blob/master/images/ont2d.png)

- ONT, 1D2 

![ont1d2](https://github.com/aechchiki/SIB_LongReadsWorkshop_ZH18/blob/master/images/ont_1d2.png)

Pretty terrible huh? Yes, definitely. Because FastQC was thought with Illumina data in mind. 

## How can I do that then? 