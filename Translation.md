# Translating COVID-19 related resources into your mother language

There are plenty of useful resources written in English and to translate them into other languages is significant to share knowledge beyond language barriers.

## Assuming contents to be translated
* Wikidata items and lexemes
* Blog posts
  * https://www.flattenthecurve.com/
* Publications at China National Center for Bioinformation: https://bigd.big.ac.cn/ncov/publication/
* (add anything)

## Agenda
* Which tool we use to translate
  * [deepL](https://www.deepl.com/)
  * [Google Translate](https://translate.google.com/)
* Platform / Translation Management Software
  * [Crowdin](https://crowdin.com/)
  * [transifex](https://www.transifex.com/)
  * [lokalise](https://lokalise.com/)
  * [GitLocalize](https://gitlocalize.com)
  * [(Portal Site)](https://www.capterra.com/translation-management-software/)
  * For Wikidata: TABernacle ([example1](https://tools.wmflabs.org/tabernacle/#/tab/sparql/SELECT%20%09%0A%09%3Fitem%0AWHERE%20%09%0A%7B%0A%20%20%3Fitem%20wdt%3AP699%20%5B%5D%20.%20%20%0A%20%20%3Fitem%20wikibase%3Asitelinks%20%3Fsitelinks%20.%0A%0A%7D%0AORDER%20BY%20DESC(%3Fsitelinks)/Lin%2Cja%2Cde%2Cnl%2Ces%2Cpt%2Cel%2Cit%2Cfi%2Cen%3BD%3BA%3BP31), [example2](https://tools.wmflabs.org/tabernacle/#/tab/sparql/SELECT%20%09%0A%09%3Fitem%0AWHERE%20%09%0A%7B%0A%20%20%3Fitem%20wdt%3AP699%20%5B%5D%20.%20%20%0A%20%20%3Fitem%20wikibase%3Asitelinks%20%3Fsitelinks%20.%0A%0A%20FILTER(NOT%20EXISTS%20%7B%0A%20%20%20%3Fitem%20rdfs%3Alabel%20%3Flang_label.%0A%20%20%20FILTER(LANG(%3Flang_label)%20%3D%20%22ja%22)%20%23with%20missing%20Japanese%20label%0A%20%7D)%0A%0A%7D%0AORDER%20BY%20DESC(%3Fsitelinks)/Lkn%2Cen%2Chi%3BDkn%2Cen%2Chi%3BAkn%2Cen%2Chi)) and Ordia ([example](https://tools.wmflabs.org/ordia/text-to-lexemes?text=At%20the%20beginning%20of%20life,%20a%20community%20of%20early%20replicons%20(pieces%20of%20genetic%20information%20capable%20of%20self-replication)%20existed%20in%20proximity%20to%20a%20food%20source%20such%20as%20a%20hot%20spring%20or%20hydrothermal%20vent.&text-language=en))
* Where to publish / Licensing
  * At this wiki?
* How we can leverage translation works by this virtual BioHackathon
* How about translating non-English contents to English, not only English to other languages
* Anything else?

## Communication Channel
* https://virtualbiohac-xt62674.slack.com/ (#translation)

## Work Summary
https://docs.google.com/spreadsheets/d/14LN9J3gKUFkfNb_lGR5OgtfhiFabVGHs7MUkzoC5oYA/edit#gid=0

## Participants
(Feel free to add your name)
* [Yasunori Yamamoto](https://github.com/yayamamo) (translating to Japanese) (coordinator)
* [Felizitas Eichner](https://github.com/Feli-Anna) (translating to German and/or Dutch)
* [Mariana G. Ferrarini](https://github.com/mariferrarini) (translating to Portuguese)
* [Laura Zaragoza Infante](https://github.com/laurazara) (translating to Spanish)
* [Asimina A. Tsirigka](https://github.com/AsiminaTsir) (translating to Greek)
* [Erwin Sentausa](https://github.com/sentausa) (translating to Indonesian)
* [Leyla Jael Castro](https://github.com/ljgarcia) (translating to Spanish)
* [Elisa Dell'Aglio](https://github.com/ElisaDellAglio) (translating to Italian)
* [Haruo Suzuki](https://github.com/haruosuz) (translating to Japanese)
* Susanna Ånäs (Creating a translation Dashboard https://wikidocumentaries.wmflabs.org/wiki/COVID-19_Global_Dashboard)
* [Shuich Kawashima](https://github.com/skwsm) (translating to Japanese)
* [Tiago Minuzzi](https://github.com/Tiago-Minuzzi) (translating to Portuguese)
* [Daniel Mietchen](https://github.com/Daniel-Mietchen) (translating to and from Wikidata)