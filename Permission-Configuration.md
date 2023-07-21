In order to ensure site security we will leverage the fine grained access control provided by Drupal. In the following sections the permissions for each role are described. Note that by default administration permissions are restricted to administrators. To access this page please go to Administration > People and then click on the Permissions tab. 

# Administer User by Role
The following matrix shows the allowed permission for each role. Please see the [[Administer Users by Role Configuration|Administer-Users-By-Role-Configuration]] page for more details. 
| Role | Project Manager | Doctor | Nurse | Coordinator | Patient|
| --- | --- | --- | --- | --- | --- |
| Project Manager | None | Create, View, Edit, Cancel | Create, View, Edit, Cancel | Create, View, Edit, Cancel | Create, View, Edit, Cancel |
| Doctor | None | None | None | None | Create, View, Edit, Cancel |
| Nurse | None | None | None | None | Create, View, Edit, Cancel |
| Coordinator | None | None | None | None | Create, View, Edit, Cancel |
| Patient | None | None | None | None | Create, View, Edit, Cancel |



# Comment

None of the roles can post or view comments. Given the nature of the site comments are not needed. 

# Contact 

Only authenticated user can use the site wide contact form. This is done to prevent spam. 

# Content Translations

Doctors, Nurses, Coordinators and Project Managers can create and edit translations. However they cannot delete translations. This will provide administrative control over the translations presented on the site. Note that other users are not permitted to translate the content.

# Drupal User

Doctors, Nurses, Coordinators and Project managers can provide translation services. Only administrators can administer translation tasks. 

# Filter 
This section allows setting up of permission to allow users to use various text formats. In this area, Anonymous users are allowed the restricted HTML format only. Rest can use the Basic HTML and Webform (default) text formats. 

# Media
Creating, editing and deleting media can be done by Project Managers. However they can only edit or delete their own media. View media permission is given to all users. 

# Node
View published content permission is provided to all users. Further refinements of permissions will be done by the permission by terms. 

# Node View Permissions
While view published content permission is provided, users (including anonymous users can also see the content created when the [[Webform Entity Handler | Webform-Entity-Handler-Configuration ]] module creates new questionnaire content after a webform submission. This is of course undesirable. We use Node view permissions to restrict view access to these nodes to only coordinators, doctors, nurses and project managers. 
Note that permission to view Article and Basic page is provided to all users so that they can view the website. Webform node content permission is not provided as access to this controlled using [[Permissions by Term Module | Permission-By-Term-Configuration]]. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/db0facc6-7557-4638-acdc-31419a546eb8)

# Permissions by Term
Project managers are allowed to assign terms on the Node edit page and user edit page. Doctors, nurses and coordinators can assign terms on the user edit page only. Thus project managers can restrict patients to a particular project and also determine which forms should be shown to the patients. Doctors, nurses and coordinators can primarily determine which terms the patient has access to. This ties in with the Administer User by Role permissions noted above. See the [[Permission by term configuration|Permission-By-Term-Configuration]] page. 

# Role delegation

Note that coordinator, doctor and nurse roles can be assigned by Project Managers whilst patient roles can be assigned by all of the above. 

# Search 
Only authenticated users can use search functionality. 

# Translation Management Core

Coordinators, Doctors, Nurses and Project Manager roles can accept / reject translation jobs as well as submit them. Project managers can create translation jobs. Only administrators can administer translation management. 

# User 
View user information permission is given to Project managers, coordinator and healthcare workers. They can also change username. Additionally they can view the users email address. Patients do not have this permission.

# Webform 
Project managers, doctors, nurses and coordinators can access the webform overview and webform help pages. Project managers can also create webform and edit / delete their own webforms. Patients can view their own webform submission. Fine grain permissions on the viewing rights for the submissions will be granted separately at each webform configuration.