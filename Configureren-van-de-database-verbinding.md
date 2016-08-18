Voordat de REST API gebruikt kan worden, moet er verbinding gemaakt worden met een database. Dit betreft een MySQL database. 
De configuratie voor de verbinding met de database is te vinden in _src/main/resources/spring.xml_.

## Spring.xml

De verbinding met de database wordt geconfigureerd door de volgende regels:

    <property name="jdbcUrl" value="jdbc:mysql://localhost:3306/ICTLABDB?zeroDateTimeBehavior=convertToNull"/>
    <property name="user" value="root"/>
    <property name="password" value=""/>

## Verbinding maken met een andere database

Om verbinding te maken met een andere database moet de regel `localhost:3306/ICTLABDB` veranderd worden. Het formaat van deze URL is: `ipadress:port/naamvandedatabase`

Daarnaast moeten de juiste credentials ingevuld worden bij `user` en `password`.

Zodra de REST API verbinding maakt met de database, zorgt hibernate ervoor dat alle tabellen worden aangemaakt. Er hoeft dus niet vooraf een .sql file gerunned te worden op de database. 