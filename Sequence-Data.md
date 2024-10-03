### **Sequence data**

The sequence data in this project derive from multiple distinct sources:

**ncbi-refseqs**: Genome-length reference sequences of [representative filovirus species](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/core/cress-refseqs-side-data.tsv). These [XML-formatted files](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/sources/ncbi-refseqs) are downloaded directly from [NCBI](https://www.ncbi.nlm.nih.gov/genbank/) and are uniquely identified within this project by their [GenBank accession numbers](https://www.ncbi.nlm.nih.gov/Sequin/acc.html).

**fasta-curated**: A non-redundant set of [filovirus-derived EVE loci](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/locus/ecv-locus-data.tsv). These [FASTA sequences](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/sources/fasta-curated-ecv) have been curated via systematic screening of whole genome sequence (WGS) assemblies using the [DIGS tool](https://giffordlabcvr.github.io/DIGS-tool/). Sequences in this source have unique IDs based on arbitrary numbering.

**fasta-refseqs**: [EVE reference sequences](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/eve/ecv-refseqs-side-data.tsv) - i.e. best-guess estimates of the ancestral sequences of the filoviruses that gave rise to EVEs. Where possible these are consensus/ancestral sequences derived from alignments [included in this project](https://github.com/giffordlabcvr/Filoviridae-GLUE/tree/master/alignments/eve/tip/). Sequence IDs used in this source correspond to the names of the unique EVE loci they represent (see [here](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1) for details).


### **Sequence-associated data**

Sequences included in this project are linked to auxiliary data in tabular format, this includes:

1.  [Basic taxonomic data](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/eve/eve-refseqs-side-data.tsv) for genome-length virus reference sequence in **ncbi-refseqs**.
2.  [Locus data](https://github.com/giffordlabcvr/Filoviridae-GLUE/blob/master/tabular/locus/eve-locus-data.tsv) for the EVE sequences in **fasta-curated**.


* * * * *