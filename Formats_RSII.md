# PacBio RSII format: HDF
*Section: Data [2/5].*

## Generation of raw data 

In PacBio, the basecalling is done according to the corresponding base-level incorporation events, calculated based on the type of fluorescent dye (unique per nucleotide), over time.

## Content of bax.h5 and bas.h5 files

Optical raw data per RSII SMRTcell is stored in a bas.h5 (a type of [HDF](https://en.wikipedia.org/wiki/Hierarchical_Data_Format)) and three associated bax.h5 (each one containing a consecutive part of the nucleotide incorporation movie).

In the bax.h5, you can find the basecalling information, alongside with metadata about the sequencing run and instrument settings. The bas.h5 file is basically there to link the bax.h5 files and contains run metadata. You can find extensive documentation about bas.h5 archive layout [here](http://files.pacb.com/software/instrument/2.0.0/bas.h5%20Reference%20Guide.pdf).

[Here](https://downloads.pacbcloud.com/public/dataset/Alzheimer_IsoSeq_2016/raw_movie_files/) you can see how a "real" run looks like. For a given movie (1 flowcell) within the run:

```
[   ] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.1.bax.h5      2014-11-29 13:05  7.8G
[   ] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.2.bax.h5      2014-11-29 13:06  7.9G
[   ] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.3.bax.h5      2014-11-29 13:08  9.2G
[TXT] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.metadata.xml  2014-11-29 13:14  4.0K
```

! Note: you can directly jump at the end of this page and get the fastq reads you need for later.

## Extraction - OPTIONAL

We will practice extraction on RNA sequencing data (RSII). 

This step is **NOT** compulsory, because it will take some time, but you are welcome to try it if you have time or just curious (or let this go during a break). 

Sorry but such PacBio data won't be possible to be subset, nor rename (since the bax/bas files are linked to each other), thus you'll get a "real life" experience here ;) 

### Get data

```
wget https://drive.switch.ch/index.php/s/8lUxzpBiLjrXyBP/download -O RNAPBsub_h5.tar.gz
```

### Extract data 

First, extract the data from the zipped folder (hint: use `tar -xzvf`).

We will use a tool in [pbh5tools](https://github.com/PacificBiosciences/pbh5tools) for extraction. This is a set of python scripts to extract fasta/q from h5 reads. The usage is detailed in the [documentation](https://github.com/PacificBiosciences/pbh5tools/blob/master/doc/index.rst). For extraction, we will need [`bash5tools.py`](https://github.com/PacificBiosciences/pbh5tools/blob/master/doc/index.rst#tool-bash5toolspy) utility.

To access usage and local documentation use flag `-h`. From manual: 
> The bash5tools.py provides mechanisms to extract basecall information from bas.h5 files.

To extract all the subreads:

```
python bash5tools.py --outFilePrefix <subreads_prefix> --outType fastq --readType Raw <input.bas.h5>
```

To extract only the CCS reads: 
```
python bash5tools.py --outFilePref <ccs_prefix> --outType fastq --readType CCS --minLength 100 <input.bas.h5>
```

## Wanna have more fun?

For future reference, you could also have extracted the subreads using `pls2fasta` utility embedded in PacBio's bioconda [blasr](https://bioconda.github.io/recipes/blasr/README.html) package. This is especially useful for data which do not contain any referenced bas file in the run (newer versions of data delivery).

You only need to: 
- install `conda` [(3.7)](https://conda.io/miniconda.html):
  - get the installer:
  - `wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh`
- follow [instructions](https://conda.io/docs/user-guide/install/linux.html):
  - launch it! `bash Miniconda3-latest-Linux-x86_64.sh`
  - press "enter" until end of License terms
  - enter "yes" (to accept the License terms)
  - enter a non-existing location for installation (for example: `/home/training/miniconda3/test/`)
- setup the necessary [channels](https://bioconda.github.io/#set-up-channels):
  - `conda config --add channels defaults`
  - `conda config --add channels bioconda`
  - `conda config --add channels conda-forge`
- ...and install your favourite PacBio[tool](https://github.com/PacificBiosciences/pbbioconda), in this specific case `blasr`: 
  - `conda install blasr`

To access usage and local documentation use flag `-h`. From manual, this utility allows you to: 

> pls2fasta Converts plx.h5/bax.h5/fofn files to fasta or fastq files. Although
         fasta files are provided with every run, they are not trimmed nor
         split into subreads. This program takes additional annotation
         information, such as the subread coordinates and high quality regions
         and uses them to create fasta sequences that are substrings of all
         bases called. Most of the time you will want to trim low quality
         reads, so you should specify -trimByRegion.


Usage then is simply: 

```
pls2fasta <input.bax.h5> <output.fastq> -fastq
```


## You're done!

Cool, now your data are "usable" for most software. 

In case you didn't have time to try, or anything went wrong, we provide a backup of PacBio subreads:

```
# extracted fastq
# subreads
wget https://drive.switch.ch/index.php/s/sdGx759jCo7BpA0/download -O RNAPBsub_fq.tar.gz
# ccs
wget https://drive.switch.ch/index.php/s/cGsicVmlpcnT6WB/download -O RNAPBccs_fq.tar.gz
```

# Next

- [[Format: PacBio Sequel | Formats_Sequel]]

# Back

- [[ Table of content | Home#table-of-content ]]
