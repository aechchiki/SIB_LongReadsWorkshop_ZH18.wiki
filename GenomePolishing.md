# Genome Assembly

## Polishing

The actual sequence of genome assembly is still not perfect, the calculation of consensus is limited by the quality scores of each base, however the signal is more complex than that.

Both PacBio and MinION have tools that exploit detailed information stored in raw sequencing data. The MinION consensus program is called [Nanopolish](https://github.com/jts/nanopolish) and the consensus programs for PacBio are called `quiver` (for RSII) and `arrow` (for Sequel), delivered together in a package called [GenomicConsensus](https://github.com/PacificBiosciences/GenomicConsensus).

Note that polishing is suited only for haploid sequences, here is a quote from GenomicConsensus FAQ :

"At present, quiver/arrow assume a haploid sample, and the behavior of on sample mixtures or diploid/polyploid samples is undefined."

## Future reference

If ever you'll need to proceed to polishing yourself, we suggest you to take a look [here](https://github.com/aechchiki/SIB_LongReadsAsmWorkshop_Lausanne18/wiki/polish_main), where we explored, in the context of a genome assembly tutorial, three of the main polishing software:

- non-specific: Racon
- PacBio-specific: Quiver
- Nanopore-specific: Nanopolish

# Next

- [[Chechpoint 3: Genome Assembly | Checkpoint3]]


# Back

Go back to [[ Table of content | Home#table-of-content ]]
