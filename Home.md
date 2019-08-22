# Welcome to the DEAGO wiki!

DEAGO generates user-friendly quality control (QC) and analysis reports for RNA-Seq datasets. These interactive reports can be opened simply in a web browser and provide a simple way of sharing information about your analysis with collaborators.

DEAGO uses a Perl wrapper module (Bio-Deago) to generate a HTML report from markdown templates by calling functions from an R package (deago).

There are three main steps to each analysis:

* Generating QC plots ([ggplot2](http://ggplot2.org/))  

* Identifying differentially expressed (DE) genes ([DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html))  

* Performing gene ontology (GO) term enrichment analyses ([topGO](https://bioconductor.org/packages/release/bioc/html/topGO.html))  

***

## Prerequisites

Before working with DEAGO, you will first need to have installed:

* [Bio-Deago](https://github.com/sanger-pathogens/Bio-Deago) (Perl module)

* [deago](https://github.com/sanger-pathogens/deago) (R package)

Note: For Sanger pathogens users, these are already available on pcs5 and farm3.

***

## User guide

The DEAGO user guide can be found [here](https://github.com/sanger-pathogens/pathogen-informatics-training/blob/master/Notebooks/DEAGO/index.ipynb).

***

## Tutorial

There is a short DEAGO tutorial [here](https://github.com/sanger-pathogens/pathogen-informatics-training/blob/master/Notebooks/DEAGO/DEAGO-tutorial.ipynb) which will give you an opportunity to look at example input data, run some DEAGO analyses and look at the output files which are generated.

*** 

## Sanger pathogens users

We also have a separate [Sanger pathogen users page](https://github.com/sanger-pathogens/pathogen-informatics-training/blob/master/Notebooks/DEAGO/Sanger-pathogen-users.ipynb) for Sanger pathogen users which shows you how to prepare your input data from the Sanger pathogen pipelines.
