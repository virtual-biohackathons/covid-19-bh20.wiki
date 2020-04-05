Creating SEIR, infection, deducing the impact of policies (or lack thereof) on infection data, prediction of future states, statistical inference from published data...

## Communication

For the time being, there is a #biostats channel on the Slack group (check out the virtual-biohackathon@googlegroups.com group for the invitation link). During the BioHackathon, we'll update this section.

### Coordination calls

- 1st e-meeting Sunday, April 5th @ 16:00 CEST, using zoom. Registration link [here](https://zoom.us/meeting/register/uZclfu-hqjwjenhvRFaf9JRf6UMU8_SpFQ) - in order to get the connection details. Feel free to ping Fotis or Janne on the slack channel if there are any issues connecting. For live notes/minutes, check the [HackMD link here](https://hackmd.io/@fpsom/covid-19-bh-biostats).

## Resources

Please check out the [Datasets and Tools page](https://github.com/virtual-biohackathons/covid-19-bh20/blob/master/datasets_and_tools.md).

Any new resources you might have in mind, please add them there directly.


## Ideas for projects

* Create reference libraries that read the Johns Hopkins repository and put data in the format of a particular language.
    - There is now an [R package for the data colated by Johns Hopkins](https://github.com/rOpenStats/COVID19)

* Implement a SEIR model (similar to here https://gabgoh.github.io/COVID/) as a function, and tested against the various data points we have (e.g. vs country or other geographical split). This can be consequently tested against the different policies in place (of which we know at least), trying to identify "interesting" cases. An interesting case could be characterized as the case of two geographical locations that implemented similar measures/policies across time, but have significantly different outcome (i.e. the SEIR model parameters do not align). For these cases, the corresponding entries of the COVID-19 phylogeny can be tested for molecular markers, as they could be of potential value. Also try to correlate the SEIR parameters to environmental data (to confirm the "_**evidence that a 1C increase in local temperature reduces transmission by 13%**_" - article [here](http://www.kylemeng.com/research) )


## Participants

* [Fotis Psomopoulos](https://github.com/fpsom) (coordinating, until someone else comes forward)
* [Janne Solanpää](https://github.com/solanpaa) (co-coordinating?)
* [JJ Merelo](https://github.com/JJ)
* [Bonface Munyoki](https://github.com/BonfaceKilz/)
* [Felizitas Eichner](https://github.com/Feli-Anna)
* [Noushin Nabavi](https://github.com/NoushinN)
* [Maciej Bak](https://github.com/angrymaciek)
* [Ceci Valenzuela](https://github.com/cecivale)
* [Arvon Clemons II](https://github.com/clemonsa)
* [Saeed Omidi](https://github.com/omidi)
* [Paul Lassmann-Klee](https://github.com/goliatl)
* [Sara Vilella](https://github.com/saravilella)
* [Gonzalo Colmenarejo](https://github.com/gcolmenarejo/)
* [Thanasis Vergoulis](https://github.com/vergoulis)
* [Kostis Zagganas](https://github.com/zagganas)
* [Laura Zaragoza Infante](https://github.com/laurazara)
* [Festus Nyasimi](https://github.com/Fnyasimi)
* [Nikolaos Pechlivanis](https://github.com/nikopech)
* [Maria Tsagiopoulou](https://github.com/MariaTsayo)
* [Güney Işık Tombak](https://github.com/brelgaven)
* [İlkay Civelek](https://github.com/ilkayc)
