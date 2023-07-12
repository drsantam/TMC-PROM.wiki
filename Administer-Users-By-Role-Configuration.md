The administer users by role module allows us to set specific permissions to allow roles like doctors, nurses, coordinators and project managers to create and edit patient accounts. Note that we are using the [[Role Delegation Module | Role-Delegation-Module-Configuration]] to allow users with the roles of Project Managers, Doctors, Nurses and Coordinators to assign the Patient role to specific user accounts (See [[Create-Roles]] page to understand more on roles). 

The following matrix shows how the permissions are organized conceptually
| Role | Project Manager | Doctor | Nurse | Coordinator | Patient|
| --- | --- | --- | --- | --- | --- |
| Project Manager | None | Create, View, Edit, Cancel | Create, View, Edit, Cancel | Create, View, Edit, Cancel | Create, View, Edit, Cancel |
| Doctor | None | None | None | None | Create, View, Edit, Cancel |
| Nurse | None | None | None | None | Create, View, Edit, Cancel |
| Coordinator | None | None | None | None | Create, View, Edit, Cancel |
| Patient | None | None | None | None | Create, View, Edit, Cancel |


# Configuration Page

Go to Configuration > Administer Users by Role Settings page and ensure that the roles of patient, coordinator, nurse, and doctor have the "Custom" option selected. Click on Save configuration to save the choices. 

[Configuration File Link](https://github.com/drsantam/TMC-PROM/blob/79877cbbe0bddc30c72ab0c474f11d6c4824bac7/Configuration%20Files%20/administerusersbyrole.settings.yaml)

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/4b124400-0011-4979-a639-88ebd376b076)

# Permissions Page

In the permissions page, we setup the fine grained permissions that allow the Project Manager role to assign user accounts to the Doctor, Nurse and Coordinator as well as Patient roles. Similarly, users with the doctor, nurse and coordinator roles can create, edit and cancel accounts for the users with the Patient role. This allows Project Managers to create accounts for the other staff, while the rest of the healthcare staff and project coordinators can then setup Patient accounts. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/7f921066-33c4-4780-a675-905c4d648699)

Please note that in order to avoid conflict with the role delegation module, the Assign roles permission is not provided. Additionally we do not allow users to use empty email addresses to register accounts and access the user overview page (as we will create a new user overview page). 
![image](https://github.com/drsantam/TMC-PROM/assets/10681456/ee8a4474-08c2-48d9-ba6a-781f3571fca2)


