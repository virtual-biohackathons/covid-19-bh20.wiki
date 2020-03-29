Creating SEIR, infection, deducing the impact of policies (or lack thereof) on infection data, prediction of future states, statistical inference from published data...

## Communication

For the time being, there is a #biostats channel on the Slack group (check out the virtual-biohackathon@googlegroups.com group for the invitation link). During the BioHackathon, we'll update this section.


## Resources

Data
- [Johns Hopkins repo](https://github.com/CSSEGISandData/COVID-19/tree/master/who_covid_19_situation_reports)
- [European Centre for Disease Prevention and Control](https://www.ecdc.europa.eu/en/publications-data/download-todays-data-geographic-distribution-covid-19-cases-worldwide)
- [Automated Data Collection: COVID-19/SARS-COV-2 Cases in EU by Country, State/Province/Local Authorities, and Date](https://github.com/covid19-eu-zh/covid19-eu-data)
- [SARS-CoV-2 sequences GenBank](https://www.ncbi.nlm.nih.gov/genbank/sars-cov-2-seqs/)
- [Kaggle competition](https://www.kaggle.com/allen-institute-for-ai/CORD-19-research-challenge#019ede0c6f1c02b64dea8e05e3bc8c7cb5811fae.json)
- [COVID Epidemiology](https://covid19.fyi/#/)  
- [NY Times data](https://github.com/nytimes/covid-19-data)
- [NHS Covid19 symptom tracker](https://covid.joinzoe.com/)

Tools
- [Penn Medicine - COVID19 Hospital Impact Model for Epidemics](https://penn-chime.phl.io/)
- [Epidemic Calculator by Gabriel Goh](https://gabgoh.github.io/COVID/)
- [Pandemic Preparedness Planning for COVID-19](http://covidsim.de/), by Markus Schwehm and Martin Eichner together with the Landesgesundheitsamt Baden-Württemberg/Germany
- [Models repo by Pedro Mendes of University of Connecticut](https://github.com/pmendes/COVID19) 
  
Models
- [Potential Long-Term Intervention Strategies for COVID-19](https://covid-measures.github.io/)

R packages
- [covid19us (R wrapper around the COVID Tracking Project API)](https://github.com/aedobbyn/covid19us)

## Ideas for projects

* Create reference libraries that read the Johns Hopkins repository and put data in the format of a particular language.
    - There is now an [R package for the data colated by Johns Hopkins](https://github.com/rOpenStats/COVID19)

* Implement a SEIR model (similar to here https://gabgoh.github.io/COVID/) as a function, and tested against the various data points we have (e.g. vs country or other geographical split). This can be consequently tested against the different policies in place (of which we know at least), trying to identify "interesting" cases. An interesting case could be characterized as the case of two geographical locations that implemented similar measures/policies across time, but have significantly different outcome (i.e. the SEIR model parameters do not align). For these cases, the corresponding entries of the COVID-19 phylogeny can be tested for molecular markers, as they could be of potential value. Also try to correlate the SEIR parameters to environmental data (to confirm the "_**evidence that a 1C increase in local temperature reduces transmission by 13%**_" - article [here](http://www.kylemeng.com/research) )


## Participants

* [JJ Merelo](https://github.com/JJ)
* [Fotis Psomopoulos](https://github.com/fpsom)
* [Bonface Munyoki](https://github.com/BonfaceKilz/)
* [Felizitas Eichner](https://github.com/Feli-Anna)
* [Noushin Nabavi](https://github.com/NoushinN)
* [Maciej Bak](https://github.com/angrymaciek)
* [Ceci Valenzuela](https://github.com/cecivale)
* [Arvon Clemons II](https://github.com/clemonsa)
* [Saeed Omidi](https://github.com/omidi)
* [Paul Lassmann-Klee](https://github.com/goliatl)
* [Janne Solanpää](https://github.com/solanpaa)