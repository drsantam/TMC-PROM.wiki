In order to ensure that patients are able to see the forms that they need to have access to and not other forms we will be using the Permissions by term module to restrict users to specific terms. 

# Projects Vocabulary

The first component of the system is to create a Vocabulary called Projects which contains a list of all projects in which patients will be enrolled in the system. This vocabulary has terms which refer to individual projects. 

For each Project name (or term in drupal lingo) we will provide a general permission to the administrators and Project manager roles such that they can see all the projects that are available. This would enable them to tag users of different roles to different projects. 

Note that as this module is intended to be used for restricting access to webforms we do not need to bother to provide this access to other healtcare workers or the patients. Project managers need this permission such that they can assign the correct Project to the doctors, nurses and coordinators who can then assign patients to only those projects. The following diagram explains the concept. 

```mermaid
flowchart TD
    id1[Project Manager]
    id2(Doctor)
    id3(Nurse)
    id4(Coordinator)
    id5[Patient]

id1 -->|"Assigns Individual Project"| id2
id1 -->|"Assigns Individual Project"| id3
id1 -->|"Assigns Individual Project"| id4
id2 -->|"Puts Patient in Allowed Project"| id5
id3 -->|"Puts Patient in Allowed Project"| id5
id4 -->|"Puts Patient in Allowed Project"| id5
id1 -->|"Puts Patient in Any Project"| id5

```
To further elaborate:
1. All Project Managers will have access to all Project Names
2. Access to Projects will be restricted for Doctors, Nurses and Coordinators. However they can be part of multiple projects. This access will be given by the project managers. 
3. Patients will be in a single Project and the assignment will be made by doctors, nurses, coordinators or directly by the project manager. 


Also there is a possibility to assign users while creating or editing each project in the vocabulary. We will leave this empty as we will be assigning patients to the term via their account page. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/76c3ba51-2ebb-4e4e-9869-b24ce24be3ba)

We also provide permission to the Project Manager to create and edit project names in the vocabulary such that they can create new projects. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/5c03c528-5f3e-469c-8920-8feaa9176176)

# Permissions by Term Permission Page

In the permissions page, we will configure the roles which can see the term permission form. This form allows users to select the term (in our case the Project name from the Projects vocabulary) for the specific user. 


## Term permission information on user edit page
We allow the coordinators, doctors, patients and project managers to see the term permission form on the user edit page. This will allow these roles to associate individual projects to patients. Thus when registering patients, these roles can associate the required Project with the Patient. Note that patient does not have access to this permission. 

## Term permission information on the node edit page
This permission is allowed for the Project Manager role who will be able to add specific Project name to the Webform node. This would prevent other roles from accidentally adding patients to projects they do not belong to. 

## Term permission on term page
We do not give this permission to other roles. 

## Settings form
Again specific roles do not have access to the settings form. Only administrators can access this form. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/8d387df9-1eca-4e97-85f8-45c5403f0e5e)
