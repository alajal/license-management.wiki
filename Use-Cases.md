# Use Cases

## Use Case 1 

### Description
Licensing manager must be able to change information that comes from the license agreement draft template.

[Trello task for this functional requirement](https://trello.com/c/RhThU45K/22-generate-license-agreement-draft-template)

### Actors
Licensing Manger

### Preconditions
* Licensing manager has logged in with company credentials
* License entry has been created in the system
* License type has been assigned to license entry
* License has a contact person.

### Postconditions
* License agreement draft template is updated with the information that the licensing manager inserted. 

### Scenario 
* Licensing manager is on the page that lists all licenses. 
* Licensing manager clicks on the desired license. 
* On the license page that opens, he clicks on "Change License Agreement Draft" button.
* This opens a small window that displays the license agreement draft text taken from the database based on the license type. This text contains standard agreement provisions, instructions on how to proceed with license application process and the address of the client company where to send the signed agreement.
* Licensing manager can place the cursor to any line in the template and change or insert text, for example an addressee name.

## Use Case 2
### Description
The system reminds the licensing manager in time of expiring licenses.

[Trello task for this functional requirement](https://trello.com/c/8yydHBaE/10-display-expiring-licenses) 

### Actors
Licensing Manger

### Preconditions
* Licensing manager has logged in with company credentials
* Licensing manager is on the front page.

### Postconditions
* List of licenses that will expire in 30 days is displayed to licensing manager.

### Scenario
* Licensing manager sees that the button "Expiring licenses" in the upper right corner of the front page has changed the background color from gray to red.
* Licensing manger clicks on this button.
* This opens a page that reads "There are X licenses expiring in 30 days" in the beginning. 
* This page also displays the list of licenses that are about to expire, with a button on the right of each license entry to open license details. 

##Use Case 3
###Description
Licensing manager can add information about the users who are allowed to use the license.

###Actors
Licensing Manger

[Trello task for this functional requirement](https://trello.com/c/Ybc0XTiz)

### Preconditions
* Licensing manager has logged in with company credentials
* Licensing manager is on the "View License Profile" page.

### Postconditions
* Table that displays authorized users is updated with new authorized user's data. 

### Scenario 
* Licensing manager clicks the button "Add Authorized Users".
* Licensing manger fills the mandatory fields "First name", "Surname", "Email" and an optional field "Occupation"
* Licensing manager clicks the "Save" button.
* New entry is displayed in the table of authorized users located above "Add Authorized Users" button.

##Use Case 4
###Description
Licensing manager can add data about applicant to the system.

Part of https://trello.com/c/9uAE00OF.

###Actors
Licensing Manager

### Preconditions
* Licensing manager has logged in with company credentials
* Licensing manager is on the main page.

### Postconditions
* New license entry has been created and it appears in "View licenses" page. 

### Scenario 
* Licensing manager clicks "Add License" from the "Licenses" accordion navigation menu or clicks on a shortcut (to be agreed on) which opens this functionality.
* Licensing manger fills the mandatory fields "Product" (drop-down menu of registered products), "Name", "Organization", "Email" and optional fields "Skype", "Phone", "Application Area".
* Licensing manager clicks the "Save" button.
* New entry is displayed on the "View Licenses" page.

###Use Case 5
###Description
Licensing manager can add information about the license's contact persons and edit/delete this information.

###Actors
Licensing manager

[Trello task for this functional requirement](https://trello.com/c/LWHzdm1f)

### Preconditions
* Licensing manager has logged in with company credentials
* Licensing manager is on the "View License Profile" page.

### Postconditions
* Table that displays contact persons is updated with new contact person's data. 
* In case of deletion or editing, database is updated and edited information is displayed. 

### Scenario 
* Licensing manager clicks the button "Add Contact Person" on the License profile page.
* Licensing manger fills the mandatory fields "First name", "Surname", "Email", "Address", "Phone", and if necessary, ticks the check box "Is Primary Contact".
* Licensing manager clicks the "Save" button.
* New entry is displayed in the table of contact persons located above "Add Contact Person" button.
* To edit a contact person's data, he clicks on the "Edit" button located on the right of each contact person's entry. This makes the fields editable.
* Licensing manager edits the necessary fields and clicks the Save button. As a result, changes are saved to database and updated information is displayed in the table.
* To delete a contact person's data, he clicks on the Delete button on the right of each contact person's entry. Confirmation box appears with yes/no options. Licensing manager confirms his wish to delete the contact person or rejects it. If he chooses "yes", the person is deleted from database and his entry disappears from the table of contact persons. 


