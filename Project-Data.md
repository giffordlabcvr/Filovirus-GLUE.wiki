## Genome Features

Filovirus-GLUE incorporates a [**standard set of filovirus genome features**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/glue/build/core/filoviridaeFeatures.glue) and defines **[their locations](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/glue/build/core/filoviridaeExplicitFeatureLocations.glue)** on reference genome sequences for each filovirus species.

* * * * *

## Sequence data

The sequence data in this project derive from multiple distinct sources:

**ncbi-refseqs**: Genome-length reference sequences of [representative filovirus species](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/core/cress-refseqs-side-data.tsv). These [XML-formatted files](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/sources/ncbi-refseqs) are downloaded directly from [NCBI](https://www.ncbi.nlm.nih.gov/genbank/) and are uniquely identified within this project by their [GenBank accession numbers](https://www.ncbi.nlm.nih.gov/Sequin/acc.html).

**fasta-curated**: A non-redundant set of [filovirus-derived EVE loci](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/locus/ecv-locus-data.tsv). These [FASTA sequences](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/sources/fasta-curated-ecv) have been curated via systematic screening of whole genome sequence (WGS) assemblies using the [DIGS tool](https://giffordlabcvr.github.io/DIGS-tool/). Sequences in this source have unique IDs based on arbitrary numbering.

**fasta-refseqs**: [EVE reference sequences](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/eve/ecv-refseqs-side-data.tsv) - i.e. best-guess estimates of the ancestral sequences of the filoviruses that gave rise to EVEs. Where possible these are consensus/ancestral sequences derived from alignments [included in this project](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/alignments/eve/tip/). Sequence IDs used in this source correspond to the names of the unique EVE loci they represent (see [here](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1) for details).



## Multiple sequence alignments (MSAs)

Several distinct categories of MSA are included in this project, each representing a distinct taxonomic level.

1.  **Tip (i)**: Virus species (genome-length alignment)
2.  **Tip (ii)**: [EVE lineages](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/alignments/eve/tip/). These alignments contain sets of EVE sequences derived from the same ancestral germline colonisation event (i.e. orthologs or duplicates)
3.  **Internal**: [Virus genera](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/alignments/eve/internal)
4.  **Root**: [Viruses and EVE reference sequences](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/alignments/virus/root)


* * * * *



