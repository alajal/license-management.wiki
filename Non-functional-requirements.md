### Non-Functional Requirements for Usability and Performance - how the system will do so what it must do
1. The licensing manager is willing to use the system continuously to negotiate and grant licenses. The user interface of the license management system must be usable without any documented instructions - user must understand how to move between different tabs, save or change and open/close templates, drafts and any other documents. Licensing manager must be able to create new license and new contact (applicant) with less than 5 minutes.
1. Number of queries doesn't exceed 100 queries per day.
2. Application is deployed in the client's infrastructure. Data is in the local webserver.
3. For storing emails and for using an email service, a mail server is integrated in the system.
4. LDAP is used to log in with company credentials. 
5. The number of simultaneous users is at most 10.
6. The number of new entries in the database is less than 10,000 per year.
7. Kasutajaliides on veebiserveri põhine; web application supports the following web browsers: Edge, Safari, Chrome, Mozilla, IE, Opera,
8. Responsive design: the size of elements and their location on page responds to the changes in the window size.
9. User input is validated. Simple login system. Users can be assigned to roles with different rights. 
10. The system is protected against the 10 most common attacks named in the OWASP list (https://www.owasp.org/index.php/Top_10_2013-Top_10). 