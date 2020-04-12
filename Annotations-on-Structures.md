# Mapping sequence data onto structures

The [SWISS-MODEL](https://swissmodel.expasy.org) team is currently involved in an [EU project to combat COVID-19](https://www.sib.swiss/about-sib/news/10659).

There we are providing protein structures as starting point for further analysis (see [here](https://swissmodel.expasy.org/repository/species/2697049)). Given the current outbreak, we would now like to accelerate our plan to map relevant annotations onto those structures. Hence, we are very much interested in tools/platforms which can automatically generate such annotations based on the latest data.

Within this hackathon, the main goals are to (see [github-repo](https://github.com/SWISS-MODEL/covid-19-Annotations-on-Structures) for details):
1. Find/generate relevant sequence data to be displayed on structures 
2. Write reusable scripts to map the sequence data onto the frame of reference of proteins (this might need translation from position on genome data to position on proteins of SARS-CoV-2 as listed [here](https://swissmodel.expasy.org/repository/species/2697049))

Additional topics of interest:
- Alternative ways to visualize the protein structures
- For RDF/JSON-LD experts: define an RDF ontology and map our json-data ([example](https://swissmodel.expasy.org/repository/uniprot/P59594.json)) to RDF to be used in other knowledge graph efforts e.g. [building on this json-ld context](https://tinyurl.com/s7p89ls)

We will provide an interface to display annotations in a similar fashion as done in our SWISS-MODEL repository (as in [this example](https://swissmodel.expasy.org/repository/uniprot/B8XC04)). Also we will be extending the structural coverage of the SARS-CoV-2 proteome by using protein predictions from colleagues participating in CASP.

## Participation

- Add your name into list below (just edit this page)
- Check out the [github repo for this project](https://github.com/SWISS-MODEL/covid-19-Annotations-on-Structures)
- Join the Slack channel [#annotations-on-structures](https://join.slack.com/t/virtualbiohac-xt62674/shared_invite/zt-cuur40oj-wdrVz50NocwVrH7vgKTdPg)

## Participants

- [Gerardo Tauriello](https://github.com/gtauriello) (on behalf of the SWISS-MODEL team) (coordinator)
- [Tomas Masson](https://github.com/tomasMasson) (Some Python programming, but I would like to contribute)
- [Sara Vilella](https://github.com/saravilella) (Interested in protein structure. Studying master's degree in Bioinformatics. Some R and Python experience :))
- [Laura Blum](https://github.com/lnblum) (interested undergrad; beginner-intermediate Python)
- [Barbara Terlouw](https://github.com/BarbaraTerlouw) (PhD student in bioinformatics; experience with structural bioinformatics, in particular protein modelling and natural product structure prediction. Advanced in Python programming.)
- [Jan T Kim](https://github.com/jttkim) -- bioinformatician with experience in various areas (including virus bioinformatics) but not a molecular modeller. Have worked on modelling and reconstructing evolution, plant morphogenesis, modelling gene regulatory networks. Computer skills include programming (mainly Python, Java, R), software development / scientific computing (make, git, shell, Linux etc.). My [toy project](https://github.com/jttkim/covid19) to warm myself up ended up related to the "Annotation of Structures" topic, I think; please comment on Slack channel.
- [Janani Durairaj](https://git.wageningenur.nl/durai001) (PhD student in structural bioinformatics; experience with protein modelling, structure alignment, and machine learning. Advanced in Python programming.)
- [Mehmet Akdel](https://gitlab.com/akdel) (PhD student in Bioinformatics; experience in algorithm development and protein structure alignment. Advanced in Python programming.)
- [Didier Barradas](https://github.com/D-Barradas) (PhD in biomedicine, experienced in structural biology specially on protein-protein interactions, I know machine learning, some deep learning, python programmer )
- [Vasilis Promponas](https://github.com/vprobon) (Expertise in protein sequence analysis, sequence repeats, compositional bias, intrinsic disorder, etc)
- [Karel Berka](https://github.com/KarelBerka) (Structural bioinformatics, specialization in protein structures, molecular modeller)
- [Thomas Lütteke](https://github.com/glycosciences) (Structural bioinformatics, glycoinformatics, head of glycosciences.de portal)
- [Michelle Gill](https://github.com/mlgill) (Structural biology, machine learning, proteomics, python)

## Context

Protein structure predictions of SARS-CoV-2 have already proven useful to several research projects. To list a few examples which used our models:
- [A potential role for integrins in host cell entry by SARS-CoV-2, Antiviral Research](https://doi.org/10.1016/j.antiviral.2020.104759)
- [Targeting Novel Coronavirus 2019: A Systematic Drug Repurposing Approach to Identify Promising Inhibitors Against 3C-like Proteinase and 2'-O-Ribose Methyltransferase](https://dx.doi.org/10.26434/chemrxiv.11888730.v1)
- [Genomic characterisation and epidemiology of 2019 novel coronavirus: implications for virus origins and receptor binding, The Lancet](https://dx.doi.org/10.1016/S0140-6736(20)30251-8)
- [Insilico Medicine publishes molecular structures for the key protein target of 2019-nCoV](https://insilico.com/ncov-sprint)
- [Targeting 2019-nCoV: GHDDI Info Sharing Portal](https://ghddi-ailab.github.io/Targeting2019-nCoV/)