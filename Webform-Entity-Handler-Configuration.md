# Why we need this ?
Webform submissions i.e. answers to questionnaires that patients provide are stored in a separate manner as compared to usual content in Drupal. The model used one where each element i.e. question on the form is stored separately and data for the element is stored in the same coloumn (EVA - Entity Value Attribute model). As a result there is an important problem for our use case. 

Usually patients will be asked to answer questionnaires and different disease groups have different questions that need to be asked. At the same time there are common questions also. As an example, for a patient with Cervical cancer we can have two questionnaires: EORTC QLQ C30 and EORTC CX24. Another patient has a head neck cancer for whom the questionnaires required are EORTC QLQ C30 and EORTC HN35. From the patients perspective, we will need to show the two Questionnaires seperately and therefore the patient with Cervical cancer will see a different questionnaire with questions from both EORTC QLQ C30 and EORTC CX24 modules whilst the patient with Head Neck Cancer will see another questionnaire with EORTC QLQ C30 and EORTC HN35 modules. 
From the perspective of the healthcare worker scoring of the EORTC QLQ C30 questionnaire will be same for both patients. However given the design of the webform module we can infer that we will need to create duplicate dashboards for the two groups of patients as the same questions will be on two seperate questionnaire. This is not only redundant but difficult to maintain in the long run. 
To overcome this issue we rely on the Webform Entity Handler Module. This allows us to map the webform submission to an entity - in this case content type. This for the above example, there will be three content types:
1. EORTC QLQ C30
2. EORTC CX24
3. EORTC HN35

The configuration of the module will be such that for both sets of patients, the responses to the EORTC QLQ C30 questionnaire will be used to create a content called EORTC QLQ C30. In other words we ensure data from two questionnaires go into the same data structure. This allows us to create a dashboard for the QLQ C30 data which will show results of both groups of patients. So from the perspective of the healthcare worker they will need to see a single page. 

The following cartoon explains the concept.
![Add a heading](https://github.com/drsantam/TMC-PROM/assets/10681456/b8db7621-4cb2-424f-8468-19109e300dec)

# Configuration

Entity Handlers are configured in each individual webform. 

# Note
Alternative ways for acheiving this:
1. **Webform Content Creator Module** : This module is available in the installation. As compared the the Webform Entity Handler the mechanism is a bit different and it provides a seperate configuration page. Webform Entity Handler on the other hand provides a Webform Handler which is generally easier to work with. Also as it is a Webform Handler the configuration gets exported also along with the webform. Copying the webform thus copies the handler also. 
2. **Webform Query** : An alternative approach where the webform submission table is queried. However this module is not under active development and not having security advisory coverage hence not considered for this project. 