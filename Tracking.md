On the mailing list several applications were mentioned.

Anyone here interested in developing a COVID-19 tracking system for
people like the NHS and the Chinese are doing? A system that will
guarantee privacy in the best possible way while still making it
possible to set alarms when you get into an infected area and can
trace people back to all contacts in case of an infection?

## Communication
Communication of this group is happening on [Slack Channel](https://join.slack.com/t/virtualbiohac-xt62674/shared_invite/zt-cuur40oj-wdrVz50NocwVrH7vgKTdPg) called #tracking
  
## Projects and Apps

### Europe
* Pan-European Privacy-Preserving Proximity Tracing [https://www.pepp-pt.org/](https://www.pepp-pt.org/)
Not yet published (07.04.2020), website says it will be Mozilla License Agreement, probably meaning Mozilla Public License

* A group in the UK and some people from tech companies are working on an
 app like this called contact tracing. React, node, typescript on top of
 neo4j.
 Below is the link to the repo for the front end.
   https://github.com/ContactTracing-app/Frontend
 The post about it is on devpost here:
 https://devpost.com/software/contact-tracing-with-neo4j-graphql-and-react

   There is also an MIT app (android and iOS) with source code in git. I
   also know this is a gov effort in Spain.

 * COVID Symptom Tracker
   https://covid.joinzoe.com/us

### North America
 * Private Kit: Safe Paths; Privacy-by-Design Contact Tracing using GPS+Bluetooth
   https://safepaths.mit.edu

### Asia
* China has closed source app called HealthCode. [NY Times article on the app](https://www.nytimes.com/2020/03/01/business/china-coronavirus-surveillance.html)

* Singapore, Trace Together
Available on the [Google Play-store](https://play.google.com/store/apps/details?id=sg.gov.tech.bluetrace&hl=en_US)
Apparently Singapore is planning to open-source theirs?
https://www.theregister.co.uk/2020/03/26/singapore_tracetogether_coronavirus_encounter_tracing_app_lessons/

* Japan
   Hello, I’m involved in a patient-tracking project, and we have
   submitted a paper of this to a conference and arXiv
   ( [1]https://arxiv.org/abs/2003.06199 ).

   We’d like to develop a mobile app that periodically checks whether an
   owner of a mobile phone visited any point close to known infected
   patients.

   Patient information is usually released by local public health
   authorities, and we’re trying to make it to be LOD, too.
   Our project homepage is here (under construction) https://www.plod.info/

## Problems related to apps
* There are not enough users. The apps are reliable only if there are enough users. Question: what is _enough_?
* False Positives: Bluetooth and Wifi get signals from devices that are further away. There wasn't actually a contact
* False Negatives: Everybody don't have mobile phones, or the app installed or they don't have bluetooth, GPS or Wifi activated
* There are many apps and they don't interoperate
* Security problems, like old Android devices that don't get security updates anymore
* Privacy problems. What information is collected and who has access to it?


## Participants
* Pjotr Prins
* Yasunori Yamamoto (coordinator)
* [Ali Haider Bangash](https://www.linkedin.com/in/hhaider5/) (coordinator)
* Jani Leinonen
* [Bonface Munyoki](https://github.com/BonfaceKilz)


