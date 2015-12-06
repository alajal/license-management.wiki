### Introduction
Client's company gives out licenses of their produced software and needs a more automated system to handle  license management. The company needs to keep an eye on license life cycle. The system should store information about the license state, life cycle of every made license (what has been done with license), license contact persons, authorized users of the license, product and release information of the license. The system is to be used internally by the client. User experience must be efficient for two of its main users - the release engineer and the licensing manager. Licensing manager is the person who communicates with the representatives of academic institutions and companies who are applying for a license and negotiates license agreements with them. Once a license agreement is signed, it is the responsibility of the release engineer to deliver the software and also the future updates.  

### Functional Requirements - what client wants and what a software system should do
1. The licensing manager and release engineer can log in to the system with their company credentials.  
2. Licensing manager can add data about applicant to the system.
3. Added data about applicant will be saved to the system's database.
4. Licensing manager must be able to create and choose~~/get~~ the template of the mail body (i.e. the standard texts used in the following three scenarios: welcoming message and instructions on how to proceed after a company or a university has applied for a license, notification about license nearing its expiration date, and notification that the license has expired ~~license agreement draft~~.
5. Licenses ~~agreement drafts (templates)~~ have two types - academic and commercial. The content of those drafts will be specified during the software developing process with client.
6. Licensing manager must be able to change information that comes from the mail ~~license agreement~~ body template.
7. After the licensing manager has added the applicant's information and corrected any other information in the template-based ~~license agreement draft~~ mail body, he can send it to the email of the applicant through the system.
8. Licensing manager must be able to change the state of the license to negotiated, canceled, waiting for signature, active, expiration nearing or terminated.
9. Licensing manager and release engineer can query licenses based on their states. 
10. Licensing manager can add information about the license's contact persons and edit/delete this information.
11. Licensing manager can add information about the users who are allowed to use the license and later ~~query~~ view the licensed users. 
12. Licensing manager can add new software product entries to the system and attach the product to a license in the system. 
13. Licensing manager and release engineer can create new release entries and attach them to products. 
14. The system shows to release engineer license owners who need licensed software delivered.
15. The system reminds the licensing manager in time of expiring licenses.
16. The system generates new mail body ~~license agreement offer~~ based on a template ~~and sends this offer to the email of license manager~~. License manager must be able to change the template-based renewal offer. 
17. Licensing manager can ask the information about all the applications from the system. 
18. Licensing manager must be able to get hold of the information about applicant's organization, contact person, email, phone, address.
19. Licensing manager must be able to get hold of the activities associated (history) with the ~~applicant/~~license owner and license.
20. Licensing manager must be able to upload ~~add information about~~ license agreement draft.
21. Licensing manager must be able to get information about licenses and the owners through inquiry by license state, license owner, license agreement number, license type.
22. Release engineer must be able to query about license owners who have updated and not updated software.
23. Release engineer must be able to notify clients with licensed software about updates and the system must remember the notification action - who have been notified and who not.
24. LDAP is used to log in with company credentials. 

###Nice-to-have Functional Requirements
21. Support management. The system is able to receive clients' questions about software installation and display the questions to the release engineer and licensing manager. Licensing manager and release engineer are able to respond to the questions. Questions-reply tread is displayed in the system. 
21. The system supports delivery of releases via Dropbox-like file-sharing subsystem. 