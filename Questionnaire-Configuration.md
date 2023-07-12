In order to configure questionnaires we adopt the following strategy:
* Questionnaires are created using webform. 
* Webform nodes are setup for each questionnaire. See [[Webform Node Configuration| Webform-Node-Configuration]] for the rationale and how this integrates with [[Permission Configuration|Permission-Configuration]] and understand the [[Patient Access Configuration Logic]].
* A View is setup which lists all Webform nodes (questionnaires) on the site. 
* Access control to the Webform nodes is provided using the [[Permission By Term Module | Permission-By-Term-Configuration]]
* Only patients can submit answers to questionnaires - this is restricted through access at the Webform level.  