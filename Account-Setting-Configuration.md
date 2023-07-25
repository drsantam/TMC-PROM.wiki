## Settings Tab

The default account setting of the Drupal website allow users to seek registration. We would like to disallow that such that users cannot attempt to register for the site. This will disallow spam registration requests. 

The following configuration options will need to be altered:
* Disable personal contact form for new users. 
* In language settings ensure Enable Translation is selected. 
* Who can register accounts - Administrators only. 
* Notification email address - choose the appropriate email address. 

Note that the default email templates are usually good and do not need to be changed. 
![image](https://github.com/drsantam/prom/assets/10681456/d72e9a97-18df-4271-b4f7-fd71ae65f599)

## Manage Fields Tab
After than in the Manage Fields Tab delete the user_picture field such that users are unable to upload their pictures. This is a privacy preserving option for patients. 

![image](https://github.com/drsantam/prom/assets/10681456/9af85064-336e-491e-a4c9-f47366e42098)

Add a new field which is of the type Entity Reference and select it to display terms from the Projects Vocabulary. This project Vocabulary is created to have terms which are the Project names. In other words we create a field that allows the user to select a project to which the patient belongs. This is then used to further restrict the questionnaires that the patient can see. We restrict the user to select a single term (project) for the account. However it can be used to create a situation where patients are belonging to more than a single project. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/6eb56b2a-dfbf-4821-a9a0-a03bd4c366a0)

When creating user accounts, the project selection dialog appears. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/b41d22b7-9e1e-4a1b-8f43-c8227230e49f)

## Manage Form Display Tab
We disable the fields, URL alias, Contact settings, Language code and Timezone from the form as these are not needed for our purposes. 
![image](https://github.com/drsantam/TMC-PROM/assets/10681456/10cc1f21-1234-4f6d-b2c7-044b5abd9e9a)


