# Transcriptome assessment

## Introduction

Now that you have finalized your assemblies for [[PacBio|PacBio: the Iso Seq pipeline]] and [[MinION| MinION: error correcting 2D reads with Canu]], we can go check the actual content of these files and get an overview of what are the transcripts that we have assembled. For this, we propose two methods here: (1) aligning the assemblies to the reference genome in splice-aware mode and (2) compare these alignments to the reference transcriptome.

As for genome assembly, there are [some metrics](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome-Assembly-Quality-Assessment) allowing to assess the quality of your transcriptome, but we're not going in the details here today. As for genome assembly, these metrics can be partitioned into two categories: (1) continuity metrics (e.g., the E90N50 transcript contig length, aka the contig N50 value based on the set of transcripts representing 90% of the expression data) and (2) completeness metrics (e.g., BUSCO to explore completeness according to conserved ortholog content).


# Next

- [[Alignment | TranscriptomeAln]]

# Back

Go back to [[ Table of content | Home#table-of-content ]]
