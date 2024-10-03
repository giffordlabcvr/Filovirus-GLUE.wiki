### **Endogenous filovirus (EVE) data**

* * * * *

We have used GLUE to organise the fossil record of filoviruses. You can access these data [in this repository](https://github.com/giffordlabcvr/Filovirus-GLUE/tree/master). This website provides a description of Filovirus-GLUE's paleovirus component, and quick links to specific data items.

![Species with endogenous filoviruses](file:///Users/robertgifford/Desktop/filo-web/website/assets/images/eve-header.jpg)

> Some of the species in which we identified EVEs derived from filoviruses left to right: xxx (*xxxx*), xxxx (*xxx*), xxx (family xxxx), xxxx (*xxxx*).

### **Relevance to viral metagenomics**

* * * * *

The EFV sequences in Filovirus-GLUE can provide a useful resource for those interested in identifying and characterising filoviruses in metagenomic datasets.

Firstly, these sequences be used to exclude any potential 'false positive' hits (i.e. sequences that seem to represent new filoviruses but in fact derive from genomic DNA).

In addition, when new filovirus species are identified, inclusion of EVEs in phylogenetic analyses can often provide useful information about their broader ecology and evolution, including (uniquely) their long-term evolution.

### **Where do the EFV data come from?**

* * * * *

EVE sequences were recovered from whole genome sequence (WGS) assemblies via **database-integrated genome screening (DIGS)** using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/).

All data pertaining to this screen are included in this repository, or in the associated "DIGS-for-EVEs" project.

-   The complete list of **vertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/digs/vertebrate-genomes-screened.csv).
-   The complete list of **invertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/digs/invertebrate-genomes-screened.csv).
-   The set of **filovirus** polypeptide sequences used as probes can be found [**here**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/digs/-probes.faa).
-   The final set of **filovirus** and **EFV** polypeptide sequences used as references can be found [**here**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/digs/eve_1_filo.ctl).
-   Input parameters for screening using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/) can be found [**here**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/digs/filo-refs.faa).

### **Paleovirus-specific schema extensions**

* * * * *

The paleovirus component of Filovirus-GLUE extends GLUE's [**core schema**](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) to allow the capture of EVE-specific data. These schema extensions are defined in [**this file**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/glue/core/filoSchemaExtensionsPaleovirus.glue) and comprise two additional table: 'locus_data' and 'refcon_data'. Both tables are linked to the main 'sequence' table via the 'sequenceID' field.

The '**locus_data**' table contains EVE locus information: e.g. species, assembly, scaffold, location coordinates.

The '**refcon_data**' table contains summary information for individual EVE insertions. It refers to the reference sequences constructed to represent each insertion, which reflect our best efforts to reconstruct progenitor virus sequences as they might have looked when they initially integrated into the germline of ancestral species.

### **EVE reference sequences and data**

* * * * *

We constructed reference sequences for EVEs using alignments of EVE sequences derived from the same initial germline colonisation event - i.e. orthologous elements in distinct species, and paralogous elements that have arisen via intragenomic duplication of EVE sequences.

![Species with endogenous filoviruses](file:///Users/robertgifford/Desktop/filo-web/website/assets/images/eve-midlevel1.jpg)

### **Multiple sequence alignments**

* * * * *

Multiple sequence alignment constructed in this study are linked together using GLUE's 'alignment tree' data structure. Alignments in the project include:

1.  A single '[**root**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/alignments/root/Filovirus.aln.fna)' alignment constructed to represent proposed homologies between representative members of major filovirus lineages (including extinct lineages represented only by EVEs).
2.  '[**Genus-level**](https://github.com/giffordlabcvr/Filovirus-GLUE/tree/master/alignments/internal/)' alignments constructed to represent proposed homologies between the genomes of representative members of specific filovirus genera and EVE reference sequences.
3.  '[**Tip**](https://github.com/giffordlabcvr/Filovirus-GLUE/tree/master/alignments/tip)' alignments in which all taxa are derived from a single EVE lineage.

### **Phylogenetic trees**

* * * * *

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the alignments included in our project.

Trees were constructed at distinct taxonomic levels:

1.  Recursively populated [**root**](https://github.com/giffordlabcvr/Filovirus-GLUE/tree/master/trees/main-root) phylogeny (Rep)
2.  [**Genus-level**](https://github.com/giffordlabcvr/Filovirus-GLUE/tree/master/trees/eve-genus) phylogenies
3.  [**EVE lineage-level**](https://github.com/giffordlabcvr/Filovirus-GLUE/tree/master/trees/eve-orthologs) phylogenies

### **Raw EVE sequences and data**

* * * * *

These are the raw data generated by [database-integrated genome screening (DIGS)](https://giffordlabcvr.github.io/DIGS-tool/). The tabular files contain information about the genomic location of each EVE. EVEs were classified by comparison to a polypeptide sequence reference library designed to represent the known diversity of filoviruses - this includes extinct lineages represented only by endogenous viral elements (EVEs).

These data were obtained via [DIGS](https://giffordlabcvr.github.io/DIGS-tool/) performed in vertebrate genome assemblies downloaded from [NCBI genomes](https://www.ncbi.nlm.nih.gov/genome/browse) (2020-07-15).

Raw data in tabular format are [**here**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/tabular/eve/efv-side-data.tsv).

Nucleotide level data in FASTA format (individual files) are [**here**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/tabular/efv-refseqs/efv-refseq-side-data.tsv).

### **Nomenclature for EVEs**

* * * * *

We have applied a systematic approach to naming EVE, following a convention developed for [endogenous retroviruses](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1). Each element was assigned a unique identifier (ID) constructed from a defined set of components.

![EFV Nomenclature](file:///Users/robertgifford/Desktop/filo-web/website/assets/images/efv-nomenclature.jpg)

The first component is the classifier 'EFLN' (endogenous filo-like nucleoprotein).

The second component is a composite of two distinct subcomponents separated by a period: (i) the name of EVE group; (ii) a numeric ID that uniquely identifies the insertion. The numeric ID is an integer identifies a unique insertion locus that arose as a consequence of an initial germline infection. Thus, orthologous copies in different species are given the same number.

The third component of the ID defines the set of host species in which the ortholog occurs.

### **Related Publications**

* * * * *

Singer JB, Thomson EC, McLauchlan J, Hughes J, and RJ Gifford **(2018)**\
GLUE: A flexible software system for virus sequence data.\
*BMC Bioinformatics* [[view]](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2459-9)

Zhu H, Dennis T, Hughes J, and RJ Gifford **(2018)**\
Database-integrated genome screening (DIGS): exploring genomes heuristically using sequence similarity search tools and a relational database. [[preprint]](https://www.biorxiv.org/content/early/2018/04/25/246835)

Gifford RJ, Blomberg B, Coffin JM, Fan H, Heidmann T, Mayer J, Stoye J, Tristem M, and WE Johnson **(2018)**\
Nomenclature for endogenous retrovirus (ERV) loci.\
*Retrovirology* [[view]](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1)

Katzourakis A. and RJ. Gifford **(2010)**\
Endogenous viral elements in animal genomes.\
*PLoS Genetics* [[view]](http://www.plosgenetics.org/article/info:doi/10.1371/journal.pgen.1001191)
