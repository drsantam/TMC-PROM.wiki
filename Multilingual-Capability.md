One of the key advantages that Drupal brings to this project is that it is inherently multi-lingual. Patients need to be able to use the website in their own language and need to do the following:
* Log in to the website
* View the questionnaires
* Answer the questionnaires
* Read additional content

We will now describe how this is setup.

# Modules
The native multi-lingual capabilities of drupal will allow translation of the content as well as the webforms. However certain additional modules are installed to ensure a better experience for translators. See also [[Enabled Modules Page | Enabled-Modules]].
* Multilingual - Core Drupal module that provides multilingual capabilities.
* Dropdown Language Switcher - Additional Module that enables the user to change the language using a dropdown. 
* Translation Management - A module that allows some additional features to the translation management system 
* Webform Translation Permission

# Extensions enabled

## Core Drupal extensions

We will enable the content, configuration and interface translation modules. These modules will need the Language Module

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/29b6fe23-28e7-41c6-adc0-260a8470e8ca)

## Permissions

### Content Translation
We allow Project Managers, Doctors and Nurses to edit and create Content Translations. We do not allow delete translation permission. That will be available to administrators only. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/04780e4d-5c5c-4aae-8d05-1ad6b6c317f3)


### Interface Translation and Configuration Translation
These permissions are available to administrators only. 


## Contributed extensions

### Translation management
The following extensions are enabled:
* Config Entity Source
* Content Entity Source
* Drupal User 
* Export / Import File
* Locales Source
* Translation Language abilities
* Translation Management Core

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/b3107146-d340-47b6-a702-178a5e09bc72)

Note that there is Translation Management Demo module that showcases the abilities of the Module. However it also installes the French and German Languages to do so. 

### Permissions
The module allows two sets of permissions. The Translation Management Core module allows us to 
1. Accept / Reject Translation Jobs
2. Create translation jobs
3. Submit translation jobs

We will allow only Project Managers to Create Translation jobs. However, Coordinators, nurses and doctors can accept/reject translation jobs and submit translation jobs. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/0d93df1c-dea9-407a-94da-4dd62238f6d9)

The Drupal User Module enables us to choose which roles can provide translation services. We allow this to Coordinators, Nurses, Doctors and Project Managers
![image](https://github.com/drsantam/TMC-PROM/assets/10681456/3eea03b8-964e-47c0-8db4-03817c79e821)


## Webform Translation Permissions
This is a small helper module that provides additional permissions for translating webforms without requiring permissions to be give for translating configuration. 

### Permissions
We enable the following permissions. Project Managers can translate any webform. Coordinators, nurses and doctors can translate own webform. 
![image](https://github.com/drsantam/TMC-PROM/assets/10681456/003b94ea-fe85-4223-b884-258b9fae75fe)
