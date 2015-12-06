## Code review

45 warnings 'import never used' could be avoided by setting 'saving actions' up in ide **-> thanks for the advice ;)**

Pretty much code in java and html files is commented out - no reason to save old/unuse code this way **-> code will be definitely refactored before delivering it to the customer**

Event class construct requires 6 argumets - decrease readability, could be used Builder pattern instead **-> good advice**

MailBody class has private fields but no public getter/setters and doesn't use fileds internally either. Reflection?
**-> it now has public getters and setters**

No unit tests, but server side is simply REST api for CRUD actions, so probably unit tests are not required

Client side is Angular - popular, probably good approach 

No data validation on server side - what happens if someone would like use REST api directrly? 
**-> REST API can be used directly, but it results in an error if wrong data type is submitted. This question could be addressed if we have time.**

Haven't found how to run tests - there are test classes, but 'mvn test' doesn't run anything and no instructions in wiki **-> fixed this, 'mvn test' now runs the tests, although some configuration is needed to run UI tests on localhost. Will add specific instructions to wiki.**

## Acceptance test

1. The licensing manager and release engineer can log in to the system with their company credentials.

Trying login with admin/admin > page continues loading, seems never updates. Have found test authorized user 'Jhon Doe' but no instruction how to generate new password or way to change pass in UI. 'Logout' button works, so probably logging in is working. **-> login and out are now functional with LDAP, but it's not possible to test it in Heroku**

2.  Licensing manager can add data about applicant to the system.

Haven't found definition of applicant in this app **-> it's part of the 'Start licensing process'. Applicant is the representative of organization and the first party to ask the license, so our client calls that person "Applicant"**

3. Added data about applicant will be saved to the system's database. 

Haven't found definition of applicant in this app **-> it's part of the 'Start licensing process'**

4. Licensing manager must be able to choose/get the template of license agreement draft.

Not implemented/not found **-> it's now implemented, with changed wording, as the requirement was initially misunderstood**

5. License agreement drafts (templates) have two types - academic and commercial. The content of those drafts will be specified during the software developing process with client.

Not implemented/not found **-> now it's implemented. The drafts are made by client with specific keywords that will be replaced with actual data about the license and customer.**

6. Licensing manager must be able to change information that comes from the license agreement draft template.

Not implemented/not found **-> it's now implemented, with changed wording, as the requirement was initially misunderstood. Agreement draft template is mailbody and that can be found under specific license view when user has chosen license type. Every license type will give choice of specific mailbodys/templates.**

7. After the licensing manager has added the applicant's information and corrected any other information in the template-based license agreement draft, he can send it to the email of the applicant through the system.

Not implemented/not found **-> it's now implemented, with changed wording, as the requirement was initially misunderstood**

8. Licensing manager must be able to change the state of the license to negotiated, canceled, waiting for signature, active, expiration nearing or terminated.

Not implemented/not found **-> now it's implemented**

9. Licensing manager and release engineer can query licenses based on their states.

Not implemented/not found **-> this is part of the search logic which mostly works, but needs some minor additions which will implemented by 16th of December latest. Licenses can be sorted by their states**

10. Licensing manager can add information about the license's contact persons and edit/delete this information.

'Contact Persons' link on 'License' page/view doesn't work **-> now it's implemented** 

11. Licensing manager can add information about the users who are allowed to use the license and later query view the licensed users.

'Add authorized person' on 'License' page/view doesn't work, but if go to 'Authorized users' tab, then can add/edit/delete users **-> now it's implemented under the Authorized Users tab**

12. Licensing manager can add new software product entries to the system and attach the product to a license in the system.

'Add product' form exists, but seems not working. **-> now it's working**

13. Licensing manager and release engineer can create new release entries and attach them to products.

Release entries could be found under product, but create/add new releases to products functionality not found **-> now it's implemented. it can be done under one product ->edit button->add release**

14. The system shows to release engineer license owners who need licensed software delivered.

When hover bell icon '0 licenses are expired in 31 days' showed **-> now it's implemented**

15. The system reminds the licensing manager in time of expiring licenses.

Couldn't test it **-> this is work in progress as the logic for calculating License Valid From and Valid Till dates changed a bit. It will definitely be implemented by 16th of December latest**

16. The system generates new license agreement offer based on a template and sends this offer to the email of license manager. License manager must be able to change the template-based renewal offer.

Not implemented/not found **-> the wording of this functional requirement has changed a bit, due to initial misunderstanding. Feature with the improved wording has been implemented by now.**

17. Licensing manager can ask the information about all the applications from the system.

Not implemented/not found **-> All the licenses with their states can be viewed under "View Licenses".** 

18. Licensing manager must be able to get hold of the information about applicant's organization, contact person, email, phone, address.

Not implemented/not found **-> Applicant is customer.This information can be found under View Licenses -> View**

19. Licensing manager must be able to get hold of the activities associated (history) with the applicant/license owner license.

License history page exists and available from licenses list view

20. Licensing manager must be able to add information about license agreement.

License edit form available but doesn't work. Press 'edit' > change data > push 'save' > return to same license page > data is not saved **-> now it's implemented**

21. Licensing manager must be able to get information about licenses and the owners through inquiry by license state, license owner, license agreement number, license type.

License search doesn't work. Inser 'i-', expecting find 'i-Voting' > push 'search' button > nothing happens **-> search is mostly functional now; needs some minor fixes, though**

22. Release engineer must be able to query about license owners who have updated and not updated software.

Not implemented/not found **-> now it's implemented and can be found under Deliveries**

23. Release engineer must be able to notify clients with licensed software about updates and the system must remember the notification action - who have been notified and who not.

Not implemented/not found **Partially implemented under Deliveries, with mail sending needing some fixes**

24. LDAP is used to log in with company credentials. 

Could not test it **-> works now**