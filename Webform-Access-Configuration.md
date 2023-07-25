# Overview
Webform access is a webform sub-module that provided access control for Webform Nodes. Please note it does not provide access control for Webform but for the Webform Nodes. This distinction is crucial to understand. 

Webforms are questionnaires. Webform nodes can be considered as containers that display the questionnaire. We prevent all patients from filling the webform (questionnaires) directly and allow access to Webform nodes using the Webform Access Control Module. The following cartoon shows the process. 

![Webform](https://github.com/drsantam/TMC-PROM/assets/10681456/d216b7da-2ee2-41a5-a1cf-87351de27f6e)

As can be seen above Webform A, B and C are linked (referenced) to the respective Webform A, B and C nodes. Using Webform Access we restrict the access to the Webform Nodes A, B and C so that designated groups are only able to answer the questions. Note that we do not wish to allow doctors / nurses and coordinators to answer the questionnaires. It is also important that the patients in group A should not be presented with the questionnaires for group B and C and they should not be able access the said questionnaire. 

# Setup

Webform Access module provides its setting through a dedicated called called Access in Webform settings page. This is slightly confusing as there is a seperate access setting for each of the webforms. Note that webform access module provides access control to Webform Nodes not the Webform. The following picture shows where you can expect to see these.

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/d38e55e5-60f5-47fc-8cd2-b71f10134bb3)

As shown in the screen shot above, the Access tab beside the configuration tab allows users to use the Webform Access configuration. Individual access control for each questionnaire is available under the settings tab for the individual webform. As shown in the image below,the access tab for Webform EORTC QLQ BR23, is the last tab under the Setting section for the questionnaire. This allows you to setup the access for the individual webform. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/1e6b3dbb-9b99-436a-9ab8-838e5365ff5b)
 

## Webform Access Control

Before starting with the Webform Access setup it is best to ensure that no one can access the webform. There are two settings that have to be set for each webform to acheive this. The first setting is to prevent the questionnaire from being displayed in its own page. Note that webforms module allows us to create a dedicated URL which shows the webform directly and this page is disabled. We have disabled this setting in the configuration for webforms so that accidentally people are able to see the webform at it's dedicated URL. This setting is available in the following path Webform > Configuration > Forms and then ensure that Form URL path section has the checkbox which states that users to post submissions from a dedicated URL for all webform is "DISABLED".

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/0fc63392-5751-4115-a538-6e1013c7a4e0)


