We have used GLUE to organise the fossil record of filoviruses. You can access these data [in this repository](https://github.com/giffordlabcvr/Filovirus-GLUE/tree/master). This website provides a description of Filovirus-GLUE's paleovirus component, and quick links to specific data items.

![Species with endogenous filoviruses](./images/eve-header.jpg)

> Some of the species in which we identified EVEs derived from filoviruses left to right: xxx (*xxxx*), xxxx (*xxx*), xxx (family xxxx), xxxx (*xxxx*).

### **Relevance to viral metagenomics**

The EFV sequences in Filovirus-GLUE can provide a useful resource for those interested in identifying and characterising filoviruses in metagenomic datasets.

Firstly, these sequences be used to exclude any potential 'false positive' hits (i.e. sequences that seem to represent new filoviruses but in fact derive from genomic DNA).

In addition, when new filovirus species are identified, inclusion of EVEs in phylogenetic analyses can often provide useful information about their broader ecology and evolution, including (uniquely) their long-term evolution.


### **Paleovirus-specific schema extensions**

The paleovirus component of Filovirus-GLUE extends GLUE's [**core schema**](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) to allow the capture of EVE-specific data. These schema extensions are defined in [**this file**](https://github.com/giffordlabcvr/Filovirus-GLUE/blob/master/glue/core/filoSchemaExtensionsPaleovirus.glue) and comprise two additional table: 'locus_data' and 'refcon_data'. Both tables are linked to the main 'sequence' table via the 'sequenceID' field.

The '**locus_data**' table contains EVE locus information: e.g. species, assembly, scaffold, location coordinates.

The '**refcon_data**' table contains summary information for individual EVE insertions. It refers to the reference sequences constructed to represent each insertion, which reflect our best efforts to reconstruct progenitor virus sequences as they might have looked when they initially integrated into the germline of ancestral species.

### **EVE reference sequences and data**

We constructed reference sequences for EVEs using alignments of EVE sequences derived from the same initial germline colonisation event - i.e. orthologous elements in distinct species, and paralogous elements that have arisen via intragenomic duplication of EVE sequences.

![Species with endogenous filoviruses](./images/eve-midlevel1.jpg)


* * * * *