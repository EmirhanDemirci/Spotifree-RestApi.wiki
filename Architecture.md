# Inleiding
Om een software architectuur te kunnen visualiseren wordt er gebruik gemaakt van een C4 model. Dit wordt gedaan door een verzameling van Context, Container, Component en Code diagrammen te maken. Dit is waar het C4-model zijn naam aan ontleent.

# Gedistribueerd
Een gedistribueerd systeem is een systeem waarvan de componenten zich op verschillende netwerkcomputers bevinden, die communiceren en hun acties coördineren door berichten aan elkaar door te geven. De componenten werken met elkaar samen om een gemeenschappelijk doel te bereiken.
![](https://github.com/EmirhanDemirci/Spotifree-RestApi/blob/master/spotifree/images/Spotifree%20structure%20V2.png)

## Spring Boot Architectuur
Spring Boot volgt een gelaagde architectuur waarin elke laag communiceert met de laag direct eronder of erboven (hiërarchische structuur).
Presentation Layer 
De presentatielaag verwerkt de HTTP-verzoeken, vertaalt de JSON-parameter naar object, verifieert het verzoek en draagt het over naar de business layer.
Business Layer
De business layer behandelt alle logica. Het bestaat uit serviceklassen en maakt gebruik van services en voert ook autorisatie en validatie uit.
Persistence Layer
De persistentielaag bevat alle opslaglogica en vertaalt bedrijfsobjecten van en naar databaserijen.
Database Layer
In de database layer worden de CRUD-Operations uitgevoerd (Create – Read – Update - Delete).DS

![](https://github.com/EmirhanDemirci/Spotifree-RestApi/blob/master/spotifree/images/architectuur%20spring%20boot.png)