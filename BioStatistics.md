Creating SEIR, infection, deducing the impact of policies (or lack thereof) on infection data, prediction of future states, statistical inference from published data...

## Project Home
[GitHub Repo](https://github.com/orgs/covid19-bh-biostats/)

## Communication

There is a #biostats channel on the Slack group (check out the virtual-biohackathon@googlegroups.com group for the invitation link). During the BioHackathon, we'll update this section.

We've setup a dedicated [GitHub organization here](https://github.com/covid19-bh-biostats). For a detailed list of all tasks, code and resources, please go there. This page will be updated for the main points only.


### Coordination calls

- 1st e-meeting Sunday, April 5th @ 16:00 CEST, using zoom. Registration link [here](https://zoom.us/meeting/register/uZclfu-hqjwjenhvRFaf9JRf6UMU8_SpFQ) - in order to get the connection details. Feel free to ping Fotis or Janne on the slack channel if there are any issues connecting. For live notes/minutes, check the [HackMD link here](https://hackmd.io/@fpsom/covid-19-bh-biostats).
- 2nd e-meeting Monday, April 6th @ 15:00 CEST, using zoom. Registration link [here](https://zoom.us/meeting/register/v5ckd-urrz4pWRzNh5vlRFTFC9kRh9D_ZQ). This will be our second, brief (~30') BioStats call. The agenda will be to review the tasks and subtasks listed [here](https://github.com/orgs/covid19-bh-biostats/projects/1).

## Resources

Please check out the [Datasets and Tools page](https://github.com/virtual-biohackathons/covid-19-bh20/blob/master/datasets_and_tools.md).

Any new resources you might have in mind, please add them there directly.

- (**new, to be added**) [Contagiousness of COVID-19 Part I: Improvements of Mathematical Fitting](https://www.r-bloggers.com/contagiousness-of-covid-19-part-i-improvements-of-mathematical-fitting-guest-post/)
- (**new, to be added**)[Assessment for the seasonality of Covid-19 should focus on ultraviolet radiation and not 'warmer days'](http://scholar.google.com/scholar_url?url=https://osf.io/397yg/download&hl=en&sa=X&d=6273272101295147084&scisig=AAGBfm1aK6izUDG5EY2P82N5l7wPLxDSZw&nossl=1&oi=scholaralrt&hist=Fp0LAqsAAAAJ:12061300051190403369:AAGBfm36WLmyKZY6fOzMgJREpMudTJB7uA)



## Participants

* [Fotis Psomopoulos](https://github.com/fpsom) (co-coordinating)
* [Janne Solanpää](https://github.com/solanpaa) (co-coordinating)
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




## Ideas for projects

Left here for reference - refer to the [covid19-bh-biostats GitHub repo](https://github.com/covid19-bh-biostats) for details.

### Project Idea #1

Implement a SEIR model (similar to [here]( https://gabgoh.github.io/COVID/)) as a function, and tested against the various data points we have (e.g. vs country or other geographical split). This can be consequently tested against the different policies in place (of which we know at least), trying to identify "interesting" cases. An interesting case could be characterized as the case of two geographical locations that implemented similar measures/policies across time, but have significantly different outcome (i.e. the SEIR model parameters do not align). For these cases, the corresponding entries of the COVID-19 phylogeny can be tested for molecular markers, as they could be of potential value. Also try to correlate the SEIR parameters to environmental data (to confirm the "evidence that a 1C increase in local temperature reduces transmission by 13%" - article [here](http://www.kylemeng.com/research) )

### Project Idea #2

Since public life can only stand still for a certain time, one could model different scenarios such as suggested by [Uri Allon](https://medium.com/@urialonw/containing-sars-cov-2-with-a-two-day-workweek-fbdea4030d30). Scenarios could include various combinations of work-week vs. lock-down (2-3, 3-2 etc.), which is either homogenous (all follow the same rhythm) or heterogeneous (rhythm is shifted) in a society. Another potential scenario is a regular switch such as a one-week-work - one-week-lock-down scenario.


### Project Idea #3

Having online SEIR models at hand is one thing, but "feeding" them with the right assumptions is another. One could establish a repository with an overview of the parameters needed combined with all identified literature sources (if possible stratified for countries). This could serve as a solid starting point e.g. for epidemiologists currently building models on regional level. 

### Project Idea #4

Create reference libraries that read the Johns Hopkins repository and put data in the format of a particular language.
 - There is now an [R package for the data colated by Johns Hopkins](https://github.com/rOpenStats/COVID19)



