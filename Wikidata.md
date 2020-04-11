# Wikidata & Wikibase

Wikidata is an umbrella term. It points to (1) the public knowledge graph aligned Wikipedia, (2) the larger community that curates this knowledge graph, (3) the underlying Wikibase, which is the infrastructure upon which the platform runs and (4) the different tools that feed on the data added to the platform. 

Wikidata is a node in the Linked Open Data cloud. It has a rich model of statements, which are not unlike nanopublications. A key interoperability layer is the RDF export, allowing SPARQL queries. The data is licenced/waived under CCZero, and trivial to integrate. It already is has a lot of information about
SARS-CoV-2 and COVID-19.
Wikibase is the underlying platform upon which Wikidata runs. This platform is also available as a docker image or a github-like system wbstack.com

## Goals

Here's a number of possible ideas (and more on the [Wikidata:WikiProject COVID-19](https://www.wikidata.org/wiki/Wikidata:WikiProject_COVID-19) page):

### Schema modelling
* better Wikidata model for clinical trials
* work on properties of clinical trials databases outside clinicaltrials.gov
* model for antibodies

#### Schemas created
* outbreak (general): https://www.wikidata.org/wiki/EntitySchema:E173
* pandemic: https://www.wikidata.org/wiki/EntitySchema:E184
* preprint: https://www.wikidata.org/wiki/EntitySchema:E185
* macromolecular complex: https://www.wikidata.org/wiki/EntitySchema:E186
* hospital: https://www.wikidata.org/wiki/EntitySchema:E187
* local outbreaks of the 2020 coronavirus pandemic: https://www.wikidata.org/wiki/EntitySchema:E188
* clinical trial https://www.wikidata.org/wiki/EntitySchema:E189
* lockdown https://www.wikidata.org/wiki/EntitySchema:E190
* coronavirus related lockdown https://www.wikidata.org/wiki/EntitySchema:E191
* virus taxon https://www.wikidata.org/wiki/EntitySchema:E192
* preprint server https://www.wikidata.org/wiki/EntitySchema:E193
* complex portal entity https://www.wikidata.org/wiki/EntitySchema:E194

### Data donations/imports
* [A FHIR RDF dataset for COVID-19 research](https://lists.w3.org/Archives/Public/public-semweb-lifesci/2020Mar/0017)

### Reuse/Visualizations and analysis
* better Scholia visualization of relevant data
* tools for faster, more efficient annotation with research papers with "main subject"


## Communication
- [Slack channel](https://join.slack.com/t/virtualbiohac-xt62674/shared_invite/zt-cuur40oj-wdrVz50NocwVrH7vgKTdPg)
- [Wikidata:WikiProject COVID-19](https://www.wikidata.org/wiki/Wikidata:WikiProject_COVID-19) and its [Discussion Page](https://www.wikidata.org/wiki/Wikidata_talk:WikiProject_COVID-19)

## Participants
* Andra Waagmeester (coordinator) 
* [Egon Willighagen](https://github.com/egonw)
* Hilmar Lapp
* Jose Emilio Labra Gayo
* Chris Mungall
* Yasunori Yamamoto
* Thomas Liener
* Girish Srinivas
* Noushin Nabavi
* Alejandro González Hevia
* Maarten Trekels
* Jasper Koehorst
* [Konrad Förstner](https://konrad.foerstner.org/) (ZB MED, Twitter: [@konradfoerstner](https://twitter.com/konradfoerstner), GitHub: [konrad](https://github.com/konrad))
* Tiago Lubiana (twitter: [@lubianat](https://twitter.com/konradfoerstner), GitHub: [lubianat](https://github.com/lubianat))
* José Mª Fernández
* Kasun Samarasinghe
* Susanna Ånäs
* Daniel Mietchen
* [Birgit Meldal](https://www.ebi.ac.uk/about/people/birgit-meldal) (curator at EMBL-EBI [Complex Portal](https://www.ebi.ac.uk/complexportal) & [IntAct](https://www.ebi.ac.uk/intact), Twitter: [@bmeldal](https://twitter.com/bmeldal))
* [Friederike Ehrhart](https://github.com/fehrhart)
* [John Samuel](https://github.com/johnsamuelwrites)
* [Samuel Jacob](https://wikidata.org/wiki/user:sj)
* Jacob John