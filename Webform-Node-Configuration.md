The Webform node is a content type that allows the display of a given webform. We will use this content type to ensure that patients belonging to a specific project only can see the questionnaire and answer the same. The following is the configuration for the same. 

## Edit tab
We do not display author name and publication date / time. 

## Manage fields
A new field called "Project Name" is created. A single project name can be selected for a given content. The body field is not deleted but will be disabled when the form is displayed. This field references to the vocabulary for projects created for [[Permission By Term|Permission-By-Term-Configuration]]. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/26fa6bfb-c33d-43be-92be-048ef0aed5bd)

## Manage Display
For the full content we will display only the form. The body field and the Project name field will not be displayed. 
![image](https://github.com/drsantam/TMC-PROM/assets/10681456/60834d5c-6d80-4d28-a37e-e14c7c5ae7ab)

## Manage Permissions
We would restrict only Project Managers to create these content type. They can also delete and edit their own created content. 
![image](https://github.com/drsantam/TMC-PROM/assets/10681456/6de12efa-48d2-44f2-83f5-4d1a166d429f)

Please see configuration file [here](https://github.com/drsantam/TMC-PROM/blob/96f373b821c93c6f5eca79589d09a76c70b452fa/Configuration%20Files%20/webform-node-configuration.yml) and the field configuration file [here](https://github.com/drsantam/TMC-PROM/blob/main/Configuration%20Files%20/field.node.webform.configuration.yaml)