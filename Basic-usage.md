# Before you start...
NETPAGE (NETwork Propagation-based Assessment of Genetic Events) is a novel computational framework for gene-based association testing of rare variants that integrates prior knowledge about tissue-specific gene interaction networks (Scelsi et al., PLOS Comp Biol 2021, in press; DOI: 10.1371/journal.pcbi.1008517).

As you know, the NETPAGE framework combines **network propagation** with **sparse regularised regression**. The code in this repo is intended to perform _only the network propagation step_; sparse regression with stability selection can easily be performed on the output of this code using the R package `stabsel` (which is also what I used in the paper).

Please make sure you also read the README file for instructions on how to set things up and all the available options.

All you need to do is to call:

`python RunNetworkSmoothingParser.py` followed by your flags, or options, of interest.

# Basic options
## --geneburden option
Suppose you have a rectangular matrix, saved in a text file, representing the burden of rare genetic variants in a sample of subjects of interest. In this matrix, rows are subjects and columns are genes. The first column of your text file must be named `PTID` and contain the subject IDs. Pass the path and name of this text file with the --geneburden option. This is required.

## --typ option
For each subject and each gene, the burden of rare variants in that gene can be either 0/1 (meaning at least one rare variant is present; this is what we call a **binary** type of input), or a continuous value (meaning how many rare variants, or any other transformation you may think of; this is what we call a **burden** type of input). Pass either the string `binary` or `burden` to describe which case you're handling with the --typ option. This is required.

## --inputnet option
Now suppose you want to apply network propagation to this input. You'll need a network structure. Your network must also be stored in a long text file with three columns: the first two columns include pairs on nodes (genes), while the third represents the value of the edge between a given pair of nodes. Pass the path and name of this text file with the --inputnet option. This is required.

## --scope option
You can see three examples of networks in the `example-files` compressed folder attached to the v1.0 release: 
* the hippocampus-specific gene interaction network from Greene et al.;
* the human protein-protein interaction network from the STRING database;
* the Human Reference Interactome (HuRI). 
Each network utilises a difference naming convention for genes or proteins. This is why you are also required to tell the programme how to interpret the gene/protein names in the file, so that it can correctly map them to their HGNC counterpart. Pass either `entrezgene`, `ensembl.gene`, or `ensembl.protein` with the --scope option. This is required.

## --effect option
Network propagation needs to know if a certain genetic variant increases or decreases the risk of a disease (or if it positively or negatively correlated with the continuous trait that you're studying). We give you four choices to handle the directionality of effect for each variant - pass your choice with the --effect option. This is required.
* `void_protectives`: set to 0 the mutation status/burden of protective genes;
* `invert_protectives`: set mutation status to -1 for protective, +1 for risk genes; this is the recommended; 
* `logOR`: replace mutation status with logOR from Fisher test (for case/control traits only);
* `none`: do nothing; this is the default.

## --outcome option
To determine which genes are protective and which are risk-increasing (see above), the programme needs to know the phenotype in relation to which protective and risk-increasing are defined. Pass the path and name of a text file containing two columns: the subject IDs and a 0/1 indicator for control/case. You can find an example file attached to the v1.0 release (`ADNI_CaseControlStatus.txt`). This is required. 


