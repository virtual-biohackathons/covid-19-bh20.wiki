# Pangenome and variation graph

We will used tools supporting the variation graph data model, as described at the [pangenome tools and workflows page](https://pangenome.github.io/), to build and distribute pangenome data structures from SARS-CoV-2 genomes.
These models are useful for diagnostic and resequencing applications.
They can also help us generate assemblies from raw sequencing data.

## Communication

Josiah: After some debate, I decided to create a second project for a [[Pangenome Browser]]. This depends on Variation graph construction, but it's certainly a different set of tasks that can be carried out independently. In order for a browser to be effective, we must have annotations aggregated/curated as a third task. I would still like us to coordinate closely.

#### Specific use cases.  

*Protein-level features*

In my personal opinion (Ben Busby), it may be particularly productive to look at the less conserved satellite genes near the S locus.  

We may also want to look at amino acid 614 of the spike protein. This is in an unstructured loop, presumably between presumably transmembrane helices.  This may be involved in immune evasion. We should look at correspondence between SARS-1 and SARS-2 at this position.  

Being able to see these loci in the context of each other, as well as the CoVID genomes in general, may be very beneficial in terms of subclassing the virus wrt human reaction.

Seconding Ben Busby's point. These types of variable regions are seen in other RNA viruses, like HIV for sure. Some are also tied to biological switches, believed to control tropism between tissues (V3 region of gp120). We might find something like that for SARS-CoV-2 if variants at the protein/amino acid level. 

*Nucleic acid-level features*

Would be interesting to see if we can look at variants near recently annotated RNA features as well. See some sources below.

HIV receptor tropism RE: V3 (some papers)

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3195025/

[V3 and V2](https://www.nature.com/articles/srep24883)

[And in HIV-2](https://academic.oup.com/jid/article/205/1/111/875841)
[SARS-CoV-2 RNA preprint](https://www.biorxiv.org/content/10.1101/2020.03.05.976167v2)

Update: I just emailed corresponding author for SARS-CoV-2 RNA preprint above to see if they are willing to share RNA mod loci from their run. Will update when they respond, but just FYI they're in AUS.

## Participants

* Erik Garrison
* [Michael Heuer](https://github.com/heuermh)
* Pjotr Prins
* Josiah Seaman ([Graph Genome Browser Consortium](http://graphgenome.org/))
* Christian Fischer
* Rutger Vos (maybe, especially if using [PanTools](https://www.ncbi.nlm.nih.gov/pubmed/27587666))
* Ben W. (maybe)
* [Simon Heumos](https://github.com/subwaystation)
* Noah Legall (maybe, I am interested in learning on what biological questions pangenomics can answer for viruses. Would be a night time endeavor for me)
* [Ali Ghaffaari](https://github.com/cartoonist) (maybe)
* [Fawaz Dabbaghie](https://github.molgen.mpg.de/fdabbagh) (maybe)
* Hao Chen 
* Jouni Sirén
* Simone Ciccolella
* Luca Denti
* [Glenn Hickey](https://github.com/glennhickey)
* Saeed Omidi (maybe)
* René Xavier
* [Knut Rand](https://github.com/knutdrand)
* [Andrea Guarracino](http://bioinformationx.com/index.php/profile/?smid=1065)
* [Flavia Villani](https://github.com/Flavia95)
* [Artem Tarasov](https://github.com/lomereiter)
* [Ben Busby](https://github.com/dcgenomics)
* [Alex Gener](https://github.com/GenerGener) Knows: HIV virology, long read sequencing + analysis (sequence, some base modification workflows), some RNA-seq. Learning: graph genome software implementation. 