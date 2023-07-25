One of the key requirements of the site is to ensure correct content access. This is done through a combination of modules. Basically two types of access are required:
1. Patients are able to answer questionnaire (not health care workers). However not all questionnaires but only those they are supposed to answer
2. Healthcare workers (Doctors / Nurses / Coordinators) are able to see answers to the questionnaires from the patients. 

Let us breakdown these two potentially competing access problems.

## Patient Access

To ensure patient access to the required questionnaires and (only patient access) the access control relies on the following steps:
* A taxonomy vocabulary called Project is created which has the names of the Project. This vocabulary will be the keystone for ensuring patients see the questionnaires they are meant to see. As we can see the Project Vocabulary has multiple Projects each of which can be referenced to the user and the content. A project can be thought of as a clinical trial in which the patient will be recruited. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/591957de-4045-458a-b3c3-5cd7f7a4da60)

* When patient accounts are created we assign them to a specific project during the account creation process. It is technically possible to assign the patient into multiple Projects but will make a bad user experience. There are other workarounds if this is anticipated using the more complex Group module.  

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/c4a954af-ffe8-418a-a410-5195b4d2cd7f)

* Questionnaires for the project are [[created|Create-a-New-Questionnaire]] and the we ensure that the access to this questionnaire is restricted so that NO ONE can create a submission. In other words it is not possible to directly submit the answers on the webform. We further restrict this eventuality by ensuring that the webform is not accessible without a [[webform node|Webform-Node-Configuration]]. Note that no one creates submission. This is crucial to ensuring that patients see questionnaires they are supposed to see. 

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/71368790-ddb7-47dc-b5cf-7a7c32d32e3c)

* [[Webform nodes|Webform-Node-Configuration]] are created which reference the said questionnaire. Each webform node has a Project name field which allows assignment of the said node to a specific project. Thus it is entirely possible to assign a single questionnaire to multiple webform nodes and assign them to specific projects. 

```mermaid
flowchart LR

id1[Questionnaire (Webform)] 
id2[Webform Node Project 1]
id3[Webform Node Project 2]
id4[Webform Node Project 4]
id1 --> id2
id1 --> id3
id1 --> id4

```