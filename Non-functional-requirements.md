### Non-functional requirements for usability and performance. 

1. Päringute(litsentside, kasutajate jms info pärimine) maht süsteemile alla 100 päringu päevas - serveri koormus üsna väike
2. Juurutus tehakse kliendi taristus - Andmed on kohalikus veebiserveris ning väljaspoolt saab ligi VPN-ga.
3. Integreeritakse meiliserver meilide hoiustamiseks ning meiliteenuste kasutamiseks.
4. Ldapi kasutamine - Näiteks sisselogimine akadeemilise asutuse kasutajaga.
5. Samaaegsete kasutajate arv on maksimaalselt 10
6. Andmebaasi kasvamine - uute kirjete arv jääb alla 10 000 kirje aastas. 
7. Kasutajaliides on veebiserveri põhine - toetatud  brauserid on edge, safari, chrome, mozilla, ie, opera
8. Responsive kujundus - Akna suuruse muutumisel muutub vastavalt ka elementide suurus ja asukoht lehel ilma segadust tekitamata.
9. Kasutajasisendid tuleb valideerida - Lihtne login süsteem. Vastavalt vajadusele lisada ka kasutajatele erinevate õigustega rollid.

owasp- Top 10 ründed. Loome süsteemi, mis on turvaline top 10 ründe suhtes. Seda võimaldavad enamjaolt kasutatavad librad ja funktsioonid.