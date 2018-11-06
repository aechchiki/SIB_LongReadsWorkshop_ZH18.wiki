# Quality check on your reads
*Section: Data [4/5].*

## Why is this important?

For many reasons, most of which are covered [here](https://scilifelab.github.io/courses/assembly/1611/files/Sequence_Quality_Assessment.pdf) (slide 3). Mostly, because we need to know better our data before deciding whether to confidently proceeding any further (or not). 

Note: it is normal to get "Quality reports" now, delivered as companion to PacBio or ONT sequencing. 


## Let's get some stats!

We will first assess our reads, in order to get a feeling for:

- total bp sum
- theoretical coverage
- N50 read length

You can come up with some solution yourself or use a prepared script: 

### Careful! 

The script accepts input in `fasta` format. Some awk magic and it's done: 

```
cat <file.fastq> | awk '{if(NR%4==1) {printf(">%s\n",substr($0,2));} else if(NR%4==2) print;}' > <file.fasta>
```

### Get the script and execute

```
wget https://drive.switch.ch/index.php/s/BIUdQPc2wSGG5vk/download -O assesV4.2.pl
chmod +x assesV4.2.pl
./assesV4.2.pl -s 1 -t 1 -i <input.fasta>
```

### Get the stats

The part that is interesting for us now is the "overall stats" part. Example:

```
overall stats

    GC ratio (in %):                            38.90
    Shortest sequence length:                      75
    Longest sequence length:                    64553
    bp-sum of all sequences :                73760116
    Number of sequences >1:                      6355
    N50 sequence length :                       19664
    NG50 sequence length :                      55118
    lower Case (#/bps/%):                           0          0    0.00
   gaps (#/bps/%):                                  0          0    0.00
```

What can you conclude?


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
It's not really meaningful for long reads data. 

## Another suggestion: IGV!  

You can also visualize your aligned data with [IGV](http://software.broadinstitute.org/software/igv/). This is especially meaningful if you have high-coverage of a gene/fragment on interest and you want to explore. 

You'll have to [download](http://software.broadinstitute.org/software/igv/download) the executable suitable for your machine, import an indexed and sorted (hint: `samtools`) alignment file (hint: `minimap2`) and the corresponding gene of interest (known fasta and annotation).

# Next

- [[Checkpoint 2 | Checkpoint2]]

# Back

- [[ Table of content | Home#table-of-content ]]
