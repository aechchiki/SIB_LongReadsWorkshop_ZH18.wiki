# Read extraction

## PacBio Sequel format: BAM

The new standard for PacBio is using a "classical" BAM format (alignment file) to store the sequences. However, this BAM has a very particular and specific PacBio header, which you can look up in detail on the [dedicated website](https://pacbiofileformats.readthedocs.io/en/3.0/BAM.html).

Data from Sequel format don't need extraction (lucky you!) so you can use them directly in downstream PacBio programs.

[Here](https://downloads.pacbcloud.com/public/dataset/AvianBrainTranscriptome/RawData/) you can see how a "real" run looks like.

For a given movie, three files are reported.

```
[   ] m54006_170729_232022.subreads.bam        2017-07-30 09:28   13G
[   ] m54006_170729_232022.subreads.bam.pbi    2017-07-30 09:28   22M
[TXT] m54006_170729_232022.subreadset.xml      2017-07-30 09:26   13K
```

The file `.bam.pbi`  simply contains a table of semantic information about each read and its alignment ("index"), necessary for some PacBio downstream software. For your information, you can generate such an index with the `pbbam` [utility](https://pbbam.readthedocs.io/en/latest/tools/pbindex.html):

`pbindex file.subreads.bam`

We won't have the time to manipulate BAM files in this tutorial. As future reference, please refer to the [PacBio BAM manipulation](https://github.com/PacificBiosciences/PacBioFileFormats/wiki/BAM-recipes#bam-file-manipulation) manual.

But, you can download those data for further manipulation ;)

```
wget https://downloads.pacbcloud.com/public/dataset/AvianBrainTranscriptome/RawData/m54006_170729_232022.subreads.bam
```

# Next

- [[ Checkpoint 2: Formats | Checkpoint2]]

# Back

Go back to [[ Table of content | Home#table-of-content ]]
