### Non-functional requirements for usability and performance. 

1. Päringute (litsentside, kasutajate jms info pärimine) maht süsteemile on alla 100 päringu päevas - serveri koormus on üsna väike.
2. Juurutus tehakse kliendi taristus. Andmed on kohalikus veebiserveris ning väljaspoolt saab ligi VPN-ga.
3. Integreeritakse meiliserver meilide hoiustamiseks ning meiliteenuste kasutamiseks.
4. Ldapi kasutamine: sisselogimine akadeemilise asutuse kasutajaga.
5. Samaaegsete kasutajate arv on maksimaalselt 10.
6. Andmebaasi kasvamine - uute kirjete arv jääb alla 10 000 kirje aastas. 
7. Kasutajaliides on veebiserveri põhine; toetatud  brauserid on Edge, Safari, Chrome, Mozilla, IE, Opera
8. Responsive kujundus: akna suuruse muutumisel muutub vastavalt ka elementide suurus ja asukoht lehel.
9. Kasutajasisendit tuleb valideerida. Lihtne login süsteem. Vastavalt vajadusele lisada ka kasutajatele erinevate õigustega rollid.
10. Kaitse kümne enamlevinud OWASP nimekirjas nimetatud ründe vastu. Loome süsteemi, mis on turvaline OWASP top 10 ründe suhtes (https://www.owasp.org/index.php/Top_10_2013-Top_10). Seda võimaldavad kasutatavad library'd ja funktsioonid.