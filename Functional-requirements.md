### Introduction
Client's company gives out licenses of their produced software and needs a more automated system to handle  license management. The company needs to keep an eye on the license life cycle. The system should remember what kind of software is delivered to the customer (along with the licenses). The system is to be used internally by the client. User experience must be efficient for two of its main users - the release engineer and the licensing manager. Licensing manager is the person who communicates with the representatives of academic institutions and companies who are applying for a license and negotiates license agreements with them. Once a license agreement is signed, it is the responsibility of the release engineer to deliver the software and also the updates that are released.  

### Requirements
1. The licensing manager is willing to use the system continuously to negotiate and grant licenses.
2. The licensing manager and release engineer can log in to the system with their company credentials. 
3. License manager can add data about applicant to the system.
4. Added data about applicant will be saved to the system's database.
5. License manager must be able to use the template of license agreement draft that is based on the license type.
6. License manager must be able to change information that comes from the license agreement draft template.
7. After the licensing manager has added the applicant's name and corrected any other information in the template-based license agreement draft, he can send it to the email of the applicant from the system.
8. Licensing manager and release engineer can register predefined license events for each license. License events are as follows: ApplicationFormAccepted, ApplicationFormRejected, AgreementDraftSent, AgreementDraftAccepted, AgreementDraftRejected, SignedContractReceived, ReleaseDelivered, RenewalOffered, RenewalAccepted, RenewalRejected. 
9. License manager must be able to change the state of the license to Negotiated, Canceled, Waiting for Signature, Active, Expiration Nearing or Terminated.
10. Licensing manager and release engineer can query licenses based on their states. 
11. Licensing manager can add information about the license's contact persons and later query this information.
12. Licensing manager can add information about the users who are allowed to use the license to the system and later query the licensed users. 
13. Licensing manager can add new software product entries to the system and attach the product to a license in the system. 
14. Licensing manager and release engineer can create new release entries in the system and attach them to products. 
17. The system shows to release engineer license owners who need licensed software delivered based on transition from the Waiting for Signature to Active state.
15. The system reminds the licensing manager in time of expiring licenses.
16. The system generates new license agreement offer based on a template and sends this offer to the email of license manager. License manager must be able to change the template-based renewal offer. 


3. The release engineer can efficiently register code deliveries when they are done.
4. The release engineer can easily notify users of versions that need to be updated.

7. License manager can ask the information about all the applications from the system. 
8. License manager must be able to get hold of the information about applicant's organization, contact person, email, phone, address.
9. License manager must be able to get hold of the activities associated (history) with the applicant/license owner.
10. License manager and release engineer can access to the system with full rights.

13. License manager must be able to add and save information about appropriate license agreement.

15. License manager must be able to get information about licenses and the owners through inquiry by license state, license owner, license agreement number, license type.


18. Release engineer must be able to query about license owners who have updated and not updated software.
19. Release engineer must be able to notify clients with licensed software about updates and the system must remember the notification action - who have been notified and who not.
20. The system must be able to receive clients' question about software and display the questions to the release engineer and license manager (nice-to-have).
21. The system must support the delivery of releases through file-sharing functionality (nice-to-have9. 