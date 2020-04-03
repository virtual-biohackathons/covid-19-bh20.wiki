# Virtual Screening

Target the binding site of the crystal structure SARS-CoV-2 main protease ([6LU7](https://www.rcsb.org/structure/6LU7) [1], [6YB7](https://www.rcsb.org/structure/6YB7) [2]) with potential inhibitors using [RxDock](https://www.rxdock.org/).

[1] Zhang, L. et al. [Crystal structure of SARS-CoV-2 main protease provides a basis for design of improved α-ketoamide inhibitors.](https://science.sciencemag.org/content/early/2020/03/20/science.abb3405) Science (2020) doi:10.1126/science.abb3405.  
[2] [Main protease structure and XChem fragment screen](https://www.diamond.ac.uk/covid-19/for-scientists/Main-protease-structure-and-XChem.html)

## Initial work

The Diamond Light Source's XChem team recently completed a successful fragment screen on the SARS-CoV-2 main protease (MPro), which provided crystal structures of the protein in complex with 55 different small molecules (fragment hits). These can be viewed interactively here. In an effort to identify candidate molecules for binding, InformaticsMatters, the XChem group and the European Galaxy team have joined forces to construct and execute a Galaxy workflow for performing and evaluating molecular docking on a massive scale, based on the set of fragment hits which are known experimentally to bind to the protein.

Learn more about this project here: https://covid19.galaxyproject.org/cheminformatics

## Communication

* **Slack:** [#htvs](https://join.slack.com/t/virtualbiohac-xt62674/shared_invite/zt-cuur40oj-wdrVz50NocwVrH7vgKTdPg)
* **Jitsi Meet:** [HTVS](https://meet.jit.si/htvs)

## Participants

* [Vedran Miletić](https://vedran.miletic.net/) (coordinator)
* [Patrik Nikolić](https://www.rxtx.tech/contact)
* Ali Haider Bangash
* [Didier Barradas](https://github.com/D-Barradas) 
* [Gonzalo Colmenarejo](https://github.com/gcolmenarejo/)

## Ideas

* Pose search parameter tuning
* Workflow automation (e.g. [KNIME](https://www.knime.com/))
* Applications of machine learning techniques