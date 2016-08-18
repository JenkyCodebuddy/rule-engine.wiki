# Lokaal

De REST api kan lokaal gestart worden op drie manieren:
* StartApplication
* Maven
* JAR

### StartApplication

Door het runnen van de StartApplication class binnen _src/main/java/jenky/codebuddy_ kan de applicatie worden gestart. 

### Maven 

Navigeer naar de root directory van het project (in dit geval de rule-engine folder). Run vervolgens het commando `mvn spring-boot:run`

### JAR

Navigeer naar de folder waarin de .jar staat. Run vervolgens het commando `java -jar naamvandejarfile.jar`

## Testen of de REST api werkt

Navigeer naar `localhost:8081`. Als de REST API succesvol is opgestart krijg je de volgende pagina te zien:
![default page restapi](http://puu.sh/qFJk5/a09ce4c7cc.jpg)

## Port veranderen

Het is mogelijk om de port te veranderen waarop de REST-API start. Dit kan nodig zijn als de port al in gebruik is, of als je gewoon een andere port wilt gebruiken. 

Navigeer binnen het project naar _src/java/resources/application.properties_. Verander de waarde van `server.port=xxxx` naar de gewenste port.
 