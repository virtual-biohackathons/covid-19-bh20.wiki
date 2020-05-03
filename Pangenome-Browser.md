**Project Website: [GraphGenome.org](https://graphgenome.org)**
## Description
Before this Hackathon, the [Graph Genome Browser Consortium](http://graphgenome.org/) was already working on implementing Pangenome Schematics: the first design capable of scaling to thousands of individuals in a single variation graph (a.k.a. Graph Genome). This hackathon will take the browser out of alpha stage and make it into a service useful for COVID-19 researchers. 

**Vision:** Our goal is to provide a public server hosting Schematize browser loaded with an up to date COVID-19 pangenome with annotations on all our knowledge of variants and their effects aggregated across the globe.  This global view of our current knowledge of the COVID-19 pangenome will be help enable faster access to data shared around the world. Virus sequence variation is relevant to vaccine targeting, virus tests, and triage. 

## Participants
* Josiah Seaman (coordinator)
* [Simon Heumos](https://github.com/subwaystation) (coordinator)
* Joerg Hagmann
* Ben Busby
* Pierre Marijon
* Toshiyuki Yokoyama
* 26+ participants

## Specification and Documentation
Join our Slack Channel: [#pangenome_browser standard](https://join.slack.com/t/virtualbiohac-xt62674/shared_invite/zt-cuur40oj-wdrVz50NocwVrH7vgKTdPg) or [from any Workspace](https://join.slack.com/share/I010JP8UMFT/nDnNhHyFXEHsPm9upxXSENub/enQtMTAxODc5MDk3MzUzNy1kNzY2MDU4NWVmMjdmNjI1NGM3NTc3ZTE2ZTNiNjU2MTA4MzExOTNmNzgyZTdlMzlkNjdmNWNlODZhNWRhZjlj)  
Extensive Documentation is available through [graphgenome.org](graphgenome.org) and on GitHub. A good place to start is introducing yourself and skills on slack and asking to be assigned an issue.  There is also a technical paper with results in progress, but I need to get permission from all the other authors before sharing it.  
* Issues can be found on our [GitHub repositories](https://github.com/graph-genome) which has [Projects](https://github.com/orgs/graph-genome/projects) for tracking cross-repo features.
    * Most issues are on the [Schematize browser](https://github.com/graph-genome/Schematize/issues)
* Deploy and local installation: Toshiyuki has created a [pipeline](https://github.com/graph-genome/pipeline) which checkout the latest versions of our repo. This is the best option to start with. User-friendly installation is one of our development goals.

## Overview
![PangenomeBrowserOverview (1)](https://user-images.githubusercontent.com/10184961/78369620-c574e180-75c5-11ea-8e4b-3964697d0d32.png)
If you want to add comments please go to [PangenomeBrowserOverview](https://drive.google.com/file/d/16rgcXQqVTGk0rZK0fSow-sPzgVxpE3z4/view?usp=sharing) which is more interactive, too.

## Computational Resources
[Sven Nahnsen](https://uni-tuebingen.de/forschung/forschungsinfrastruktur/zentrum-fuer-quantitative-biologie-qbic/team0/dr-sven-nahnsen/) and Simon Heumos from the [Quantitative Biology Center](https://uni-tuebingen.de/en/research/research-infrastructure/quantitative-biology-center-qbic/) were able to acquire [deNBI Cloud](https://www.denbi.de/cloud) resources for our project and hackathon.
The [deNBI Cloud](https://www.denbi.de/cloud) currently provides one VM of 28 cores, 64GB RAM and 1TB storage for our `COVID19 Pangenome Visualization`. The deNBI cloud [covid-19-resources](https://cloud.denbi.de/covid-19-resources/) lists us as one of the available resources to fight COVID19.

This small VM will help us to create pangenome graphs and test our software. It is not meant for permanent data storage or permanent server hosting.

Simon Heumos will act as an admin for the cloud instance. Please see [deNBI Usage Rules CovidViz](https://docs.google.com/document/d/1P9QuHsK3ZR9ik6LCOICGq46vUg2kJOXW1kTcE8UX25I/edit?usp=sharing) for access instructions. Read the document carefully!
