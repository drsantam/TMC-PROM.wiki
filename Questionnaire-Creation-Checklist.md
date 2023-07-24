The following checklist should be followed when creating a new questionnaire (PROM). See how to access the page to create these questionnaires [[here | Create-a-New-Questionnaire]]. 

# Pre-flight checklist

:heavy_check_mark:  Check if the questionnaire administration rights has been obtained from the organization / person responsible for the same. Some questionnaires need special permission for electronic administration. 

:heavy_check_mark:  Confirm the language translations that are available.See this [[page|Translation-Management]] for details. 

:heavy_check_mark:  Check if any branching logic is to be applied. If so document that carefully

# Flight Checklist

:heavy_check_mark:  Check if the questionnaire has been created already with the administrators. If not create a template questionnaire first. Copy the template to the main questionnaire once done. See this [[page| Setting-Up-Questionnaires]] to understand the process.

:heavy_check_mark: If created earlier then copy the template questionnaire. This is usually the easiest to get started as it will have all the elements viz. questions, scoring rules, translations and the entity handler configuration

:heavy_check_mark: If not start by creating the questionnaire. Note that in electronic displays it is a good practice to present the questions one after another in separate pages. This ensures that attention is not diverted away from question text by the next question. Use webform cards to ensure a smooth user experience.  See this [[page| Setting-Up-Questionnaires]] to understand the process.

:heavy_check_mark: When adding the question choose a consistent naming scheme. Note that the webform module will give an automatic "KEY" name from the title you typed. Ensure that the Key is not inconsistent. We generally following the following convention : questionnaire name acronym_question number. As seen in the screenshot below, the question is in full text but the key is hn35_q31 where hn35 is the acronym for the eortc HN35 module and q31 is question number 31. Follow the question numbering scheme in the questionnaire as it helps later when doing calculations. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/90181c88-66fc-44d6-807e-3adf0f1150c3)

:heavy_check_mark: Add visibility rules if questions need to be visible based on answers to previous answers (a.k.a braching logic / skip logic). 

:heavy_check_mark: Add scoring rules using the computed twig field. This will enable the scoring of the form.  See this [[page| Setting-Up-Questionnaires]] to understand the process. Code examples for Computed Twig calculations are provided [[here|Twig-Calculations]].

:heavy_check_mark: Add translations to the webform. 

:heavy_check_mark: Add entity handler to ensure data of the webform gets saved to the correct content. See rationale for this here and how to do this here. Usually if a webform is duplicated, then the entity handler configuration, translations and scoring will come with the duplicated webform. See the dedicated [[page|Webform-Entity-Handler-Configuration]] for this.

:heavy_check_mark: Add a [[webform node reference|Webform-Node-Configuration]] so that the webform can be accessed by the patients after configuring the [[settings|Webform-Settings]] correctly. To understand the logic of why this is needed see the [[Patient Access Congfiguration Logic|Patient-Access-Configuration-Logic]] page
