### Non-functional requirements for usability and performance. 

1. Number of queries doesn't exceed 100 queries per day.
2. Juurutus tehakse kliendi taristus. Andmed on kohalikus veebiserveris ning väljaspoolt saab ligi VPN-ga.
3. For storing emails and for using an email service, a mail server is integrated in the system.
4. LDAP is used to log in with company credentials. 
5. The number of simultaneous users is at most 10.
6. The number of new entries in the database is less than 10,000 per year.
7. Kasutajaliides on veebiserveri põhine; web application supports the following web browsers: Edge, Safari, Chrome, Mozilla, IE, Opera,
8. Responsive design: the size of elements and their location on page responds to the changes in the window size.
9. User input is validated. Simple login system. Vastavalt vajadusele lisada ka kasutajatele erinevate õigustega rollid.
10. Kaitse kümne enamlevinud OWASP nimekirjas nimetatud ründe vastu. Loome süsteemi, mis on turvaline OWASP top 10 ründe suhtes (https://www.owasp.org/index.php/Top_10_2013-Top_10). Seda võimaldavad kasutatavad library'd ja funktsioonid.