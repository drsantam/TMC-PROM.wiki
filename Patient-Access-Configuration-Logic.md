The key goal of this is to ensure that:
1. Patients are able to see the questionnaires they are supposed to fill. They should not have to see other questions. 
2. Doctors, Nurses and Coordinators can create Patient accounts and ensure that they see only the forms they are meant to see. 
3. Project managers will control which projects doctors, nurses and coordinators are able to be a part of. They can also do this for the patient accounts. 

In order to do so we leverage the following modules:
1. [[Permission by term | Permission-By-Term-Configuration]]
2. [[Administer Users By Role | Administer-Users-By-Role-Configuration]]
3. [[Role delegation | Role-Delegation-Module-Configuration]]

The logic is as follows:
1. The central access control is provided by Permission By Term module which allows us to assign terms - in this case projects to content. We show the questionnaires as content and assign the Project Name to each of them. This is possible as each questionnaire is generally linked to the project. After configuration of the module, users who are in the named project will be only able to see the form. 
2. We ensure healthcare workers and project managers are able to assign patients to the projects. They are also able to create accounts for patients and assign them to individual projects. 
3. Once assigned, the patients are able to see the questionnaires related to the project they are a part of and nothing else.
4. Doctors, Nurses and Coordinators are unable to fill the questionnaires themselves as they are restricted from doing so by the webform configuration. 
5. Finally project managers are able to create projects, edit projects and also assign the roles of doctors, nurses and coordinators to the user accounts they have created. 