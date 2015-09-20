### Non-Functional Requirements for Usability and Performance - how the system will do so what it must do

1. Response time of one query is less than 5 seconds. Unless there are more than 4 queries coming at the same time, then it can take more seconds. We can use browser developer tools in order to check the time of one query.
2. Application is deployed in the client's infrastructure. Data is in the local server. To test this requirement we will see if the whole license management system will work if it is connected with clients' local server. Then we will take off the local server and see if the system still works. If it doesn't we will make assumption that the system will only work with the client's server.
4. System must use client's mail server in order to send emails to the customers. 
3. LDAP is used to log in with company credentials. 
5. The number of simultaneous users is at most 10.
6. The number of new entries in the database is less than 10,000 per year.
7. Kasutajaliides on veebiserveri põhine; web application supports the following web browsers: Edge, Safari, Chrome, Mozilla, IE, Opera,
8. Responsive design: the size of elements and their location on page responds to the changes in the window size.
9. User input is validated. Simple login system. Users can be assigned to roles with different rights. 
10. The system is protected against the 10 most common attacks named in the OWASP list (https://www.owasp.org/index.php/Top_10_2013-Top_10). 