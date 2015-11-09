## Iteration 3

### License Management System Version 2.1 Release Notes
This page documents the new features and known bugs included in the License management system release.

Application's testing environment: https://license-management.herokuapp.com/         

### Application
Covered core use cases:                           
* The system reminds the licensing manager in time of expiring licenses.              
Task: https://trello.com/c/8yydHBaE                  

* Licensing manager can add information about the users who are allowed to use the license.              
Task: https://trello.com/c/I191iHRg                    

* Licensing manager can add data about applicant to the system.             
Task: https://trello.com/c/p44jIcio                

              

Use cases in progress:      
* Licensing manager must be able to change information that comes from the license agreement draft template.                     
Tasks:   
https://trello.com/c/RhThU45K                   

* Licensing manager can add information about the license's contact persons and edit/delete this information                 
Task: https://trello.com/c/LWHzdm1f          
 


### Build Process       
See application's "Read me".

### Automated tests           
Task: https://trello.com/c/jh6DN9YF

### Continuous Integration                                   

### Requirements                        
Prototypes for:    
["3-step-licensing-process button" use case](https://drive.google.com/open?id=0B2xcg67X1hjnbl9aUEFxZUVXdnM)      
["Licenses view" and "One license view and it's sub views"](https://drive.google.com/open?id=0B2xcg67X1hjnZVFoaU05ajFSUnM)   
 

### Scope     
Everything in Trello's "To Do" list is done by the end of the course.
Tasks: 
https://trello.com/c/ECfNCoDg                
 

**Date of the release:** 
8.11.2015

**Additions:** 
* Possibility to edit data of the person who is authorised to use the license
* Possibility to delete data of the person who is authorised to use the license
* Application header contains bell shaped notification icon. If this bell is yellow, there are licenses that will expire in 31 days. If this bell is white, there will be no licenses expiring in 31 days.
* A click on an entry in expiring licenses table leads to a license's profile page
* Added event system to log events. Events can be viewed on main page, separate view for all events and a view for individual license                         
* 3-state-licensing-process button that allows user to add new customer and new product as well as create new license based this information           
* Basic structure for adding license agreement draft template 
* Logging in using LDAP
* Automated tests for use cases 2 and 4


**Changes:**
* form for adding data about a person who is authorized to use the license now opens as the last row in the table (instead of a separate form below the table).
* no separate "add license" link/button

**Known Bugs:**                                           
1. Re-adding chosen product and customer as new product or customer to database - https://trello.com/c/nUS4lc5o                
2. Single product adding is missing: at the moment it is connected with whole licensing process, but it should be separate process as well - https://trello.com/c/bagkgbVB                
3. Cannot log out when using LDAP - https://trello.com/c/5nkRsdDP

**Bug Fixes:**
1. Licenses of a certain customer not displayed correctly on customer profile page.

**Iteration 3 tag**:        
**Iteration 3 release:** 

