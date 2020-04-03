# Fair Data

As an initial remark about data sharing: SARS-CoV-2 genomes are sequenced by a variety of different institutions, who submit their results to GISAID.org. From there, these data are only accessible after making a user account and then clicking through the UI to get the record you want. Simply fetching all genomes (it's only a few hundred, and they're 30k bases each so it's not a huge set) is currently not possible at all, let alone via an API.  

## Communication

Coming.

## Participants

* Mark Wilkinson (coordinator)
* Michel Dumontier
* Stian Soiland-Reyes
* Philippe Rocca-Serra
* Evangelos Pafilis
* Susanna-Assunta Sansone
* Lynn Schriml

## Ideas

### Repackage SARS-CoV-2 sequences

* https://www.ncbi.nlm.nih.gov/genbank/sars-cov-2-seqs/

### FAIRify (add metadata, identifiers, etc) reproducible research

For instance describe/package as an [RO-Crate](https://w3id.org/ro/crate/):  (MDW: note that I have spoken with the RO Crate team, and they think the use of LDP as the container system for Crates would be a good idea.  that's what I plan to do...)

* https://doi.org/10.26434/chemrxiv.11871402.v4
* https://github.com/galaxyproject/SARS-CoV-2

### Accumulate missing properties

Set up a Wiki page where people can deposit any properties/classes that are currently missing from existing ontologies.  We could then contact appropriate vocabulary providers and try to have these added.


### Workflow Hub - registering COVID-19 workflows as FAIR


* Sub-topic: [Workflow Hub](https://github.com/virtual-biohackathons/covid-19-bh20/wiki/Workflow-Hub)


Working with ELIXIR effort, this project proposes to set up an early pre-production instance of the EOSC-Life Workflow Hub, `covid19.workflowhub.eu`, to be a registry that gather the COVID-19 workflows and their metadata.  Part of the tasks here is also to curate the existing workflows and help making them interoperable, reusable and reproducible.

The curated metadata will be in a FAIR format based on [RO-Crate](https://w3id.org/ro/crate/) and BioSchemas annotations and where possible contributed back to the workflow's origin GitHub repositories.

For details, tasks and participants, see sub-topic [Workflow Hub](Workflow-Hub).
