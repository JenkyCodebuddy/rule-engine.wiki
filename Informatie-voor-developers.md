Hier zal informatie verteld worden die van belang is voor developers die mogelijk de REST API verder willen ontwikkelen of uitbreiden.

## Spring boot

De REST API is ontwikkeld in spring boot. Een handige tutorial om op gang te komen met spring boot kan [hier](https://spring.io/guides/gs/actuator-service/) worden gevonden. De configuratie van spring is te vinden in _src/main/resources/spring.xml_.

## Hibernate

Verder wordt er gebruik gemaakt van het ORM Hibernate. Dit gebeurt in combinatie met het DAO (Data access objects) design pattern. Hibernate wordt gebruikt in combinatie met spring. Dat wil zeggen dat spring alle sessies managed die worden gemaakt met hibernate. Hierdoor hoeven we niet met de hand elke sessie te beheren. De configuratie hiervoor is te vinden in _src/main/resources/spring.xml_

## JSON web tokens

Voor authenticatie worden JSON web tokens gebruikt. Hiermee wordt ervoor gezorgd dat we van elke request kunnen achterhalen van welke gebruiker deze afkomstig is. Een gebruiker krijgt een JSON webtoken zodra hij inlogt, en deze wordt elke keer meegestuurd zodra er een request wordt gemaakt. 

## Mappenstructuur

Elke package binnen _src/main/java/jenky/codebuddy_ heeft zijn eigen verantwoordelijkheid. In het kort:
* controllers: hierin staan alle controllers. Dit zijn de endpoints die aan kunnen gesproken kunnen worden. 
* database: dit is de DAO laag, hierin staan onder andere de queries die direct uitgevoerd worden op de database.
* models: hierin staan alle models die worden gebruikt voor het opslaan van data. _Entities_ bevat de models die nodig zijn voor hibernate. _Rest_ bevat de models die nodig zijn voor het teruggeven van data in JSON.
* services: hierin staan alle services. In de services staat alle business logica. Elke controller spreekt een eigen service aan. Het inrichten van de REST API op deze manier zorgt voor duidelijke scheiding tussen de controller laag en de business logica.
* token: hierin staan de classes die gebruikt worden om tokens te genereren. 
