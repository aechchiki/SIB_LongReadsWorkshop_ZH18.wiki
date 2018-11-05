# PacBio Sequel format: BAM
*Section: Data [3/5].*

The new standard for PacBio is using a "classical" BAM format (alignment file) to store the sequences. However, this BAM has a very particular and specific PacBio header, which you can look up in detail on the [dedicated website](https://pacbiofileformats.readthedocs.io/en/3.0/BAM.html).

Data from Sequel format don't need extraction (lucky you!) so you can use them directly in (most) downstream PacBio programs.

[Here](https://downloads.pacbcloud.com/public/dataset/AvianBrainTranscriptome/RawData/) you can see how a "real" run looks like.

For a given movie, three files are reported.

```
[   ] m54006_170729_232022.subreads.bam        2017-07-30 09:28   13G
[   ] m54006_170729_232022.subreads.bam.pbi    2017-07-30 09:28   22M
[TXT] m54006_170729_232022.subreadset.xml      2017-07-30 09:26   13K
```

The file `.bam.pbi`  simply contains a table of semantic information about each read and its alignment ("index"), necessary for some PacBio downstream software. For your information, you can generate such an index with the `pbindex` [utility](https://pbbam.readthedocs.io/en/latest/tools/pbindex.html). As usual, the `xml` file contains sequencing run metadata.

Some programs though need the input in fasta/q format instead of bam. We won't have the time to manipulate BAM files in this tutorial. As future reference, please refer to the [PacBio BAM manipulation](https://github.com/PacificBiosciences/PacBioFileFormats/wiki/BAM-recipes#bam-file-manipulation) manual.

You can also convert your "old" basecalled RSII files into Sequel-like bam (for pipeline compatibility), by converting the basecalled bax.h5 (`bax2bam`)[https://github.com/PacificBiosciences/PacBioFileFormats/wiki/BAM-recipes] then align it (`pbalign`). Both these utilities are also available through Bioconda! ;) check them out .


## Wanna have more fun?

However, if you have time or want to do that, you can convert this format also using utilities embedded in PacBio's bioconda (as in the previous page). 

As exercise, for example, you can try to convert a bam file into a fastq. For this you need a PacBio bam file and its corresponding index file:

```
# a tiny subset of the Avian dataset
wget https://drive.switch.ch/index.php/s/rmVRnGXbfmuzTfx/download -O PBbam.tar.gz
```

You can try to convert this into fastq using the utility `bam2fastx` from PacBio's bioconda. 

You only need to: 
- install `conda` [(3.7)](https://conda.io/miniconda.html)
- follow [instructions](https://conda.io/docs/user-guide/install/linux.html) 
- setup the necessary [channels](https://bioconda.github.io/#set-up-channels)
- ...and install your favourite PacBio[tool](https://github.com/PacificBiosciences/pbbioconda), in this specific case `bam2fastx`

To access usage and local documentation use flag `-h`. 

For example, conversion to (default zipped) fastq is simply: 

```
bam2fastq -o <output> <file.pb.bam>
```

(note, when downloading real data, make sure to also dowload the index! otherwise the command will fail)

## You're done!

If you had issues converting, or just didn't have time for that, here is a subset of the original dataset,  converted to fastq:

```
# pacbio FASTQ from BAM
wget https://drive.switch.ch/index.php/s/LzXCP94TanTXaF0/download -O PBbam_subset.fastq.gz
```

# Next

- [[ Checkpoint 2: Formats | Checkpoint2]]

# Back

- [[ Table of content | Home#table-of-content ]]
