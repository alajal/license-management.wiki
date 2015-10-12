
## Iteration 1
* [Project Plan](https://github.com/alajal/license-management/wiki/Project-plan)

* [Functional Requirements](https://github.com/alajal/license-management/wiki/Functional-requirements)

* [Non-Functional Requirements](https://github.com/alajal/license-management/wiki/Non-functional-requirements)

* [Analysis Document ](https://github.com/alajal/license-management/wiki/Analysis-document-%28needed-by-the-client%29)

* [Use Cases](https://github.com/alajal/license-management/wiki/Use-Cases)


## Iteration 2

Application's testing environment: https://license-management.herokuapp.com/         
Task: https://trello.com/c/7Tx6T79G

### Application
Covered core use cases: 

* Add, view and edit license(s)    
Tasks:   
https://trello.com/c/9uAE00OF      
https://trello.com/c/Ybc0XTiz

* Add and view product(s)    
Tasks:     
https://trello.com/c/4lTRXYe7    


### Build Process and Deployment       
See application's "Read me".

### Continuous Integration    
CI environment: https://travis-ci.org/alajal/license-management        
Task: https://trello.com/c/FQpt9FSF  

### Detailed Requirements        

https://github.com/alajal/license-management/wiki/Use-Cases 


### UI Wireframes/Mockups    
https://drive.google.com/file/d/0B2xcg67X1hjnWEhUeXBhZU9tZE0/view?usp=sharing     
Download .zip file. Click on random html file from the unzipped folder. The browser should show the interactive prototype.

### Scope     
Everything in Trello's "To Do" list is done by the end of the course. The list will be modified and new tasks will be added during the course.   

### License Management System Version 1.1 Release Notes
This page documents the new features and known bugs included in the License management system release.

**Overview of the product:** 
License management system is an application developed to the client who is issuing licenses for the software products that are developed in their company. It allows two of its main users - the licensing manager and the release engineer - to manage licenses from a central application, by enabling the release manager to register products and their releases, to register licenses, to connect licenses with their contact persons and authorized users, to send the license applicants/owners template-based notifications, i.e. license agreement drafts and reminders of the expiring licenses. Release engineer can query the license owners to whom it is necessary to send the software and product updates. 

**Date of the release:** 
11.10.2015

**Additions:** 
* possibility to register product with mandatory Name field and optional Release Number field
* possibility to view all the registered products
* possibility to view all the registered licenses
* possibility to open license profile which contains the following functionality:
  * possibility to edit Applicant Name, Organization, Email, Phone, Skype, Application Area and save the changes
  * possibility to view registered authorized users and add a new one, with the table updated with the new authorized user data after the release manager clicks the save button. Mandatory information about authorized user includes first name, surname, email. Occupation is an optional field.
* possibility to register License Owner, by filling in a form with the following mandatory fields: Name, Address, Webpage, Registration Code, and the following optional fields: Phone, Bank Account, Fax, Faculty.
* possibility to view registered license owners. 

**Removals:**
No removals compared to the first iteration.

**Changes:**
* license form contains a mandatory Product field - a drop-down menu of all the registered products in alphabetical order

**Known Bugs:**
No identified bugs.

**Bug Fixes:**
No bug fixes. 

**Iteration 2 tag (click on commit id)**: https://github.com/alajal/license-management/tags        
**Iteration 2 release:** https://github.com/alajal/license-management/releases