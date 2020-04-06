Creating a tool for phylogenetic analysis of COVID-19 sequence data

## Communication

For the time being, there is a #phylogeny channel on the Slack group (check out the virtual-biohackathon@googlegroups.com group for the invitation link). During the BioHackathon, we'll update this section.

## Resources

Please check out the [Datasets and Tools page](https://github.com/virtual-biohackathons/covid-19-bh20/blob/master/datasets_and_tools.md).

Any new resources you might have in mind, please add them there directly.

Tools (brainstorm section) - particular tools can be added in the Resources page
- multiple sequence alignment tools, e.g. clustal omega, muscle, mafft
- phylogenetic inference tools, e.g. PhyML, RAxML, IQ-TREE, MrBayes (Bayesian), BEAST or BEAST2 (Bayesian)
- sequence rate evolution analysis tools, e.g. PAML, HyPhy (Phyphy: Python wrapper for Hyphy)
- Visualization of trees, e.g. ETE toolkit (Python API; has a wrapper for PAML)

## Ideas for projects

- Working on the phylogeny of COVID 19 (similar to [this analysis](https://dna-explained.com/2020/03/12/phylogenetic-tree-of-novel-coronavirus-hcov-19-covid-19/), and more connected to [this article](https://www.sciencedirect.com/science/article/pii/S0896841120300469) in terms of receptors and conserved sites).
- To be implemented as a rerunnable workflow for when new sequence data come available
- Easily deployable, runnable in public cloud
- Connected to other COVID 19 analysis workflows and their emerging I/O standards
- incongruence between phylogenies and compositional features (e.g. GC content, k-mer abundance, amino acid and synonymous codon usage)

The current list of [SARS-CoV-2 sequences GenBank](https://www.ncbi.nlm.nih.gov/genbank/sars-cov-2-seqs/) can be used for this purpose, and, if developed as a workflow, it can connect to the ["main" public sequence resource deliverable/task](../PublicSequenceResource) - possibly also to the [biostatistics](../BioStatistics) and the [Machine Learning](../MachineLearning) ones.

As for technical implementation, it would make sense to implement this as a rerunnable workflow (e.g. Snakemake or CWL) that is therefore connected to the [Workflows](../Workflows) activity. As available sequence data continues to grow, some of the analysis steps are going to become computationally expensive. (For example, running BranchSiteREL or similar analyses.) Hence, we should plan for scaling out to [HPC cloud infra](../Cloud-Computing).


## Participants

* [Fotis Psomopoulos](https://github.com/fpsom)
* [Rutger Vos](https://github.com/rvosa)
* [Tomas Masson](https://github.com/tomasMasson)
* [Mario Rubio](https://github.com/mrubio-chavarria)
* [Haruo Suzuki](https://github.com/haruosuz)
* [Festus Nyasimi](https://github.com/Fnyasimi)
* Salvador Capella-Gutierrez
* [Yrjö Koski](https://github.com/ykoski)
* [Erik Garrison](https://github.com/ekg)

