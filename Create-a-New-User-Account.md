Project Managers, Doctors, Nurses and Coordinators can create accounts for users on the Website in addition to administrators. However a hierarchy of roles is present so Project Managers cannot create accounts for administrators and doctors cannot create accounts for project managers. See the details of this hierarchical role system in [[Roles Configuration| Create-Roles]] page.

The ability to create accounts is provided to all of these roles to ease the account creation process for new patients. The default URL for the page where new user accounts are created is [site-name]/admin/people/create

<iframe width="560" height="315" src="https://www.youtube.com/embed/7ps5kspVFns" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The following flowchart shows the key aspects of creating an user account on the system. 

```mermaid
flowchart TD
id1[Setting up User Credentials]
id2[Setting up User Roles]
id3[Setting up User Permissions]
id4[Setting up User Preferred Language]
id5[Contact Settings]
id6[Setting up User Language Translation Skills]
id1 --> id2 --> id3 --> id4 --> id5 --> id6
```
## Setting Up User Credentials 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/5bfcd998-6baf-474e-9e76-c3e64dbfe2a1)

Start by entering the email address, username and password for the user. Note that users can reset their passwords from their own account edit page. Ensure that the user has a active status so that they can enter the website. This allows us to block users after their period of use on the system is over. 

## Setting Up User Roles 
![image](https://github.com/drsantam/TMC-PROM/assets/10681456/af6bde62-655c-4b86-be0f-bb0d69320e87)

In the above screenshot the roles that can be provided to a user on the system are available. The authenticated user role is a default role available to all users who are registered on the system. Patients who will fill questionnaires should be provided with the role of "Patient" while healthcare workers should be provided with the required roles. Note Project Managers cannot register accounts for new Project Managers and Administrators. Clicking the checkbox called notify users of new account will result in a mail being sent out to the user informing them about the account credentials and is a good practice. 

## Setting Up User Permissions

The next set of configurable item is Permissions. This is essentially akin to assigning patients to specific projects in the system. This allows us to ensure that patients see the questionnaire they are supposed to see and not the others. Note that it is recommended that patients are assigned to a single project for the optimal user experience. However it is entirely possible to assign them to multiple projects. 

It is possible to assign doctors, nurses and coordinators to specific projects. As these roles can create user accounts, it may be prudent to give them access to projects they are a part of. If a single or multiple projects are selected for a given user with the role of doctor, patient or coordinator they will be able to see only those project(s) when they are subsequently creating account for the patients. This way the chance of assigning patients to the wrong project reduces. Please see the [[Permissions By Term Configuration | Permissions-By-Term-Configuration]] page for more details. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/174c49de-404c-4e19-babf-33f08927982e)

## Setting up User Language Preferences
The next setting is Language setting. This allows you to set the preferred language for the patient and once set will ensure that the patient sees the site in the designated language without having to select the language by themselves. This is also recommended to be set during registration of the patient account. For other users who are likely well versed with English, the default English language is to be kept. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/a21cf25e-2864-43bd-a818-22b41f9783f6)

## Contact Settings
The contact settings allows the user to be contacted using the contact form. This should be disabled as it prevents users from contacting the said user. The locale settings need not be changed. The default setting of Kolkata is fine as it selects the Indian Standard Time (GMT + 5:30) time zone. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/1508b32a-4915-470e-9c22-7accabede245)

## Defining User Language Translation Skills
The final setting is translation skills. This comes from the Translation management module and allows us to set the translations skills the user has so that appropriate translation tasks can be assigned to them. Leave this blank for patients as they are not going to be assigned translation tasks. Doctor, Coordinator and Nurse role users can do translations, hence the same can be assigned to them. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/925c66a0-9a08-4215-9b43-fc372eb7bdce)

