Welcome to the **Filovirus-GLUE** User Guide!

### Project Overview

* * * * *

Filovirus-GLUE is a specialized resource designed to support the comparative genomic analysis of filoviruses (family *Filoviridae*), developed using the [GLUE software framework](https://github.com/giffordlabcvr/gluetools).

This resource leverages the GLUE software framework, providing an efficient, standardized platform for analyzing viral genomes. By integrating sequences, annotations, and relational data into a comprehensive, extensible system, Filovirus-GLUE facilitates advanced computational analysis, reducing the need for manual data handling and enabling researchers to focus on scientific discovery.

### Key Features

* * * * *

1.  **Comprehensive Genomic Database**: Filovirus-GLUE integrates a curated collection of filovirus genome sequences from various species, providing a robust foundation for comparative genomics research.

2.  **GLUE Framework Integration**: Built on the GLUE software framework, Filovirus-GLUE offers an extensible platform for efficient, standardized, and reproducible computational genomic analysis of filoviruses. The GLUE framework links sequences with complex metadata, allowing for rich, context-driven queries and analyses. It supports customizable genomic analyses tailored to specific research questions, allowing flexibility in research design.

3.  **Standardized Data Formats**: All genomic data, including sequences, alignments, and annotations, are standardized, ensuring consistency and interoperability across analyses.

3.  **Standardization of the Virus Genome Coordinate Space**:  Filovirus-GLUE includes fully-annotated reference sequences for all known filovirus species, providing a robust foundation for comparative research. All sequences use the coordinate space of a chosen reference sequence, maintaining consistency across analyses. Alignments constructed at distinct taxonomic levels are linked via a common set of reference sequences, facilitating genomic comparisons.facilitating genomic comparisons.

4.  **Built for Comparative Genomics**: Sequence data in Filovirus-GLUE is organized in a phylogenetically-structured manner, allowing users to explore evolutionary relationships more completely. Richly anotated reference sequences enable rigorous comparative genomic analysis related to conservation, adaptation, structural context, and genotype-to-phenotype associations.

5.  **Efficient and Reproducible Data Management**: Filovirus-GLUE enhances efficiency through the reuse of high-value data items, such as multiple sequence alignments, while ensuring reproducibility by providing a platform for sharing standardized analyses.


### Getting Started

* * * * *

To begin using Filovirus-GLUE for comparative genomic analysis, follow these steps:

1. **Install GLUE**: First, install the GLUE software framework, which forms the backbone of Filovirus-GLUE. You can either opt for a native installation or use Docker, depending on your preferences and system setup.

2. **Download and Import the Core Project**: Once GLUE is installed, download the Filovirus-GLUE core project, which contains the essential filovirus sequences, annotations, and alignment data. After downloading, import the core project into GLUE to start working with the data.

3. **Optionally Build Genus Extensions**: Expanded sets of taxa comprehensively representing specific genera can be imported.

4. **Build additional project layers**: Filovirus-GLUE can be extended with additional project layers, which contain specific datasets and analysis tools. For example, the Filovirus-GLUE-EVE extension integrates endogenous viral element (EVE) sequences derived from filoviruses.

* * * * *
