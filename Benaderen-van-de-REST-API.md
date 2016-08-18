De REST API kan benaderd worden via POST en GET requests. Om POST en GET requests te testen kan Postman worden gebruikt.


## Postman

Postman is een programma wat gebruikt wordt om requests naar een API te simuleren. Postman kan [hier](https://goo.gl/wXg9dn) gedownload worden.

## Endpoints

Binnen de REST API zijn er verschillende endpoints waar requests naar gemaakt kunnen worden. De data die wordt meegestuurd met elke request moet in de headers staan.<br><br> In de volgende afbeelding staan alle huidige endpoints met de bijbehorende informatie: ![endpoints](http://puu.sh/qFLHr/463853b5b3.png)

## De eerste requests

Hier zullen we een aantal requests laten zien die gemaakt kunnen worden met de REST api. 

### User aanmaken

1. Om een user aan te maken moet er een POST worden gedaan naar `/signup`. Bij deze request moet je de gewenste username meesturen in de headers. Dit moet je doen onder de key `email`. Als we bijvoorbeeld een user aan willen maken met het emailadres `testuser@test.com` doen we dat met Postman als volgt: ![post1](http://puu.sh/qFVY9/2e6664a31b.png) **Belangrijk!** de responseCode die je ziet in de response JSON geeft aan of een request is geslaagd of niet. 200 geeft een succesvolle request aan, en 400 een gefaalde request. De responseCode wordt toegelicht in de responseMessage. Een voorbeeld van een gefaalde request:<br>
![fail](http://puu.sh/qFWsH/e85489b2ef.png)

2. Vervolgens wordt er een verificationcode opgestuurd naar het emailadres wat is opgegeven. Deze code moet gebruikt worden om de user te verifiëren. Verfieren gebeurt door een POST te doen naar `/signup/verify`. De verificatiecode moet in de headers worden meegestuurd onder de key `verificationcode`. Daarnaast moet het gewenste wachtwoord van de gebruiker mee worden gestuurd onder de key `password`. Dit ziet er als volgt uit: ![post2](http://puu.sh/qFWe9/e5a856e542.png) Nu is er een nieuwe user aangemaakt met als email `testuser@test.com` en wachtwoord `test123`. 

### Inloggen

1. Om in te loggen met een nieuw aangemaakte user, moet er een POST gedaan worden naar `/login`. Bij deze request moet je het emailadres en het wachtwoord meesturen in de headers. Dit ziet er als volgt uit: ![post3](http://puu.sh/qFWDz/1bf37abf90.png)

2. Zodra een gebruiker succesvol ingelogd is, krijgt hij als responseMessage een serie tekens terug. Dit is het token wat met elke request mee moet worden gestuurd. Aan de hand van dit token kan de REST api zien welke gebruiker een request maakt. Op deze manier kan er data van een gebruiker worden opgehaald.

### Voorbeeld request met token

1. Nu een token verkregen is, kunnen er requests gedaan worden naar verschillende endpoints (zoals te zien valt in het excel sheet helemaal bovenaan de pagina). We zullen als voorbeeld een request doen naar `/profile`. Hier krijgen we allemaal verschillende data terug van een gebruiker die van belang zijn voor zijn profiel. Het enige wat er mee moet worden gestuurd in de headers, is het token. De request ziet er dan als volgt uit: ![get](http://puu.sh/qFWTZ/adb2a000a6.png)  
De JSON voor het grootste gedeelte leeg, omdat de gebruiker net is aangemaakt. Aan de responsecode is te zien dat de request gelukt is. <br><br> Op deze manier kunnen er requests gedaan worden naar de andere endpoints binnen de REST api.













