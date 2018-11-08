# Alignment

*Section: Transcriptome assessment [2/4].*

We will use [GMAP](http://research-pub.gene.com/gmap/) as splice-aware aligner suitable for long reads to align the experimental datasets to the reference genome. A splice-aware aligner allows to see the positions to the reference genome directly by mapping RNA-seq reads to the reference genome, not only the transcriptome. This allows to, for example, detect new isoforms other than the annotated (constituting the transcriptome).

The reason why we chose this aligner are mainly two: (1) GMAP appears to be one of the best according to our [benchmark work](https://www.biorxiv.org/content/early/2017/04/11/126656) taking as parameters the accuracy and the speed, and (2) allows to directly save the output in GFF format, which is very handy for comparison to the reference annotation (next section).

## Get the reference 

First, we need to download the reference genome from Ensembl. Alternatively, you can also use the assembly you built in the genome assembly part :)

```
wget ftp://ftp.ensemblgenomes.org/pub/metazoa/release-36/fasta/drosophila_melanogaster/dna/Drosophila_melanogaster.BDGP6.dna.chromosome.4.fa.gz
gunzip -d Drosophila_melanogaster.BDGP6.dna.chromosome.4.fa.gz
mv Drosophila_melanogaster.BDGP6.dna.chromosome.4.fa Dmel_chr4.fasta
```

## GMAP: map transcripts

Then, we need to build the GMAP hash index on the reference genome. This will create a subfolder containing the index for your genome within the folder from which you execute the commands:
```
gmap_build -d <gmap_index_name> -D <path/to/index/> Dmel_chr4.fasta
# -d: string for the index name
# -D: path to the genome to be indexed
```

Finally, we can run the alignment:
```
gmap -d <gmap_index_name> -D </path/to/index/> <input_reads> -f gff3_match_cdna > <gmap_output>.gff3
# -d: string for the index name
# -D: path to the genome to be indexed
# -f: specifies the output format, in our case gff3
```

You may repeat the mapping (no need to repeat the indexing!) for fasta/q files of:
- PacBio IsoSeq
- ONT 2D
- ONT 1D2

So we can then align them all to the reference and see how they compare.

Note: ignore warnings concerning "no paths found". This was reported in an [issue](https://github.com/christopher-vollmers/Mandalorion/issues/1) and actually means that the read is of "too low quality" to be taken into account. Just let it go.

## Backup

In case you had any issues computing the previous steps, we provide an archive with the output of the 3 alignments:

```
wget https://drive.switch.ch/index.php/s/L9KIT9ZSImmze0b/download -O gmap_out.tar.gz
```

# Next

- [[Compare to reference | TranscriptomeRefBased]]

# Back
- [[ Table of content | Home#table-of-content ]]
