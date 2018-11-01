# PacBio RSII format: HDF
*Section: Data [2/5].*

## Generation of raw data 

In PacBio, the basecalling is done according to the corresponding base-level incorporation events, calculated based on the type of fluorescent dye (unique per nucleotide), over time.

## Content of bax.h5 and bas.h5 files

Optical raw data per RSII SMRTcell is stored in a bas.h5 (a type of [HDF](https://en.wikipedia.org/wiki/Hierarchical_Data_Format)) and three associated bax.h5 (each one containing a consecutive part of the nucleotide incorporation movie).

In the bax.h5, you can find the basecalling information, alongside with metadata about the sequencing run and instrument settings. The bas.h5 file is basically there to link the bax.h5 files and contains run metadata. You can find extensive documentation about bas.h5 archive layout [here](http://files.pacb.com/software/instrument/2.0.0/bas.h5%20Reference%20Guide.pdf).

[Here](https://downloads.pacbcloud.com/public/dataset/Alzheimer_IsoSeq_2016/raw_movie_files/) you can see how a "real" run looks like. For a given movie within the run:

```
[   ] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.1.bax.h5      2014-11-29 13:05  7.8G
[   ] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.2.bax.h5      2014-11-29 13:06  7.9G
[   ] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.3.bax.h5      2014-11-29 13:08  9.2G
[TXT] m141129_125831_42161_c100698142550000001823143403261592_s1_p0.metadata.xml  2014-11-29 13:14  4.0K
```

## Extraction - OPTIONAL

We will practice extraction on RNA sequencing data (RSII). 

This step is **NOT** compulsory, because it will take some time (aprox. 20min total), but you are welcome to try it if you have time (or let this go during a break). Sorry but such PacBio data won't be possible to be subsetted, thus you'll get a "real life" experience here ;) 

### Get data

```
wget https://drive.switch.ch/index.php/s/GWPawZQIl18xsKt/download -O h5Ua5p8N_m160615_134828_42182_c101000182550000001823232709161602_s1_p0.1.bax.h5.gz
wget https://drive.switch.ch/index.php/s/E2b6AUXtFv5UfVV/download -O sKMD6RWZ_m160615_134828_42182_c101000182550000001823232709161602_s1_p0.2.bax.h5.gz
wget https://drive.switch.ch/index.php/s/CHAlwWD23vcjI6T/download -O 5Nt2FMHz_m160615_134828_42182_c101000182550000001823232709161602_s1_p0.3.bax.h5.gz
wget https://drive.switch.ch/index.php/s/jogtBHHmlJJMiYa/download -O zIBwvvve_m160615_134828_42182_c101000182550000001823232709161602_s1_p0.bas.h5.gz
```

*Note* since the bax/bas files are linkes to each other, we cannot rename the files either. Sorry about those long names ;)

### Extract data

We will use a subset of [pbh5tools](https://github.com/PacificBiosciences/pbh5tools) for extraction. This is a set of python scripts to extract fasta/q from h5 reads. The usage is detailed in the [documentation](https://github.com/PacificBiosciences/pbh5tools/blob/master/doc/index.rst). For extraction, we will need [`bash5tools.py`](https://github.com/PacificBiosciences/pbh5tools/blob/master/doc/index.rst#tool-bash5toolspy) utility.

To access usage and local documentation:

```
bash5tools.py -h
```

To extract those reads, we suggest:

```
bash5tools.py <file.bas.h5> --outFilePrefix <prefix> --readType subreads --outType fastq
```

## You're done!

Cool, now your data are "usable" for most software. 

In case you didn't have time to try, or anything went wrong, we provide a backup:

```
# extracted PB_RNA_RSII.fastq
# add here!
```

# Next

- [[Format: PacBio Sequel | Formats_Sequel]]

# Back

- [[ Table of content | Home#table-of-content ]]
