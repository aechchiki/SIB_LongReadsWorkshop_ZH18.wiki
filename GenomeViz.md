# Genome Assembly

## Visualisation of the assembly graph

Both Canu and Miniasm generate genome assembly graphs in `.gfa` format which you can visualize e.g. with [Bandage](https://github.com/rrwick/Bandage/wiki).

You can find .zip containers of binaries for Mac, Linux and Windows in the software folder in your working directory or from the [official download page](http://rrwick.github.io/Bandage/). You can try to download these locally on your computer and execute them.

Warning! There are a few dependencies which are described in `.txt` files within these containers. If it does not work off straight, don't worry we will visualize a few ones together.

## Example

Here is the output of Bandage for PacBio assembly using Miniasm:

![Visualization example](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/bandage_miniasmPB1.png)

## For future reference:

1. Convert sam to  binary

```
# requires samtools
samtools view -h <asm.miniasm.remap.sam> | samtools sort -o <asm.miniasm.remap.bam>
```

2. Index the bam file

```
# requires samtools
samtools index -o <asm.miniasm.remap.bam>
```

3. Calculate the coverage over the assembled pieces

```
# requires bedtools
bedtools genomecov -ibam <asm.miniasm.remap.bam> -bga -g  <asm.miniasm.fasta> > <asm.miniasm..bedGraph>
```

# Next

- [[Genome Polishing | GenomePolishing]]


# Back

Go back to [[ Table of content | Home#table-of-content ]]
