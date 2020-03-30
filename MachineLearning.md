Investigating Multi-Layer Perceptrons, Convolutional Neural Networks, Regression Models, and Ensembl methods for prediction of disease progression, impact of geographical distribution, etc.

_(Side Note: There seems to be some overlap between this Task and the [BioStatistics](https://github.com/virtual-biohackathons/covid-19-bh20/wiki/BioStatistics) Task. It may be worth considering merging these two.)_

## Communication

For the time being, there is a #machinelearning channel on the Slack group (check out the virtual-biohackathon@googlegroups.com group for the invitation link). During the BioHackathon, we'll update this section.


## Resources

Data
- [Johns Hopkins repo](https://github.com/CSSEGISandData/COVID-19/tree/master/who_covid_19_situation_reports)
- [European Centre for Disease Prevention and Control](https://www.ecdc.europa.eu/en/publications-data/download-todays-data-geographic-distribution-covid-19-cases-worldwide)
- [Automated Data Collection: COVID-19/SARS-COV-2 Cases in EU by Country, State/Province/Local Authorities, and Date](https://github.com/covid19-eu-zh/covid19-eu-data)
- [SARS-CoV-2 sequences GenBank](https://www.ncbi.nlm.nih.gov/genbank/sars-cov-2-seqs/)
- [Kaggle](https://www.kaggle.com/covid19)

Tools:
- [Coronavirus Tracker API](https://github.com/ExpDev07/coronavirus-tracker-api)
- [R package for the data colated by Johns Hopkins](https://github.com/rOpenStats/COVID19)
- [Penn Medicine - COVID19 Hospital Impact Model for Epidemics](https://penn-chime.phl.io/)
- [Epidemic Calculator by Gabriel Goh](https://gabgoh.github.io/COVID/)
- [Pandemic Preparedness Planning for COVID-19](http://covidsim.de/), by Markus Schwehm and Martin Eichner together with the Landesgesundheitsamt Baden-Württemberg/Germany
- [Models repo by Pedro Mendes of University of Connecticut](https://github.com/pmendes/COVID19)
- [Worldometers COVID19 real-time stats](https://www.worldometers.info/coronavirus/)

## Ideas

Machine learing requires much computing resources, in many cases GPUs. [Kubeflow](https://www.kubeflow.org/), as a highly portable and cloud native platform for workflows, is highly optimised for machine learning. Containerised workloads can easily be ported onto it.

- Apply Markovian Clustering (MCL) on the currently available SARS-CoV-2 sequences GenBank sequences in order to identify potential groupings beyond the traditional phylogenetic ones. Apply both at the NT and the AA level, based on a number of distance metrics (aka e-value, string distance, etc).


## Participants

* [Fotis Psomopoulos](https://github.com/fpsom)
* [David Yuan](https://gitlab.ebi.ac.uk/TSI)
* [Elizabeth Pereira](https://github.com/ejp4gf)
* [Lukas Heumos](https://github.com/zethson/)
* [Yachee Gupta](https://github.com/yacheegupta/)
* [Simon Verheyen](https://github.com/simon-verheyen/)
* [Gonzalo Colmenarejo](https://github.com/gcolmenarejo/)
* [Maciej Bak](https://github.com/angrymaciek)
* [Ceci Valenzuela](https://github.com/cecivale)
* [Aneesh Panoli](https://github.com/aneeshpanoli)
* [Alexandros Dimopoulos](https://github.com/alex-dem)