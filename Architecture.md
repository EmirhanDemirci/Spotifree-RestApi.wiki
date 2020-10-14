# Inleiding
Om een software architectuur te kunnen visualiseren wordt er gebruik gemaakt van een C4 model. Dit wordt gedaan door een verzameling van Context, Container, Component en Code diagrammen te maken. Dit is waar het C4-model zijn naam aan ontleent.

## Context Diagram (Level 1)

![](https://github.com/EmirhanDemirci/Spotifree-RestApi/blob/master/spotifree/images/Context%20Diagram.png)

## Container Diagram(Level 2)

![](https://github.com/EmirhanDemirci/Spotifree-RestApi/blob/master/spotifree/images/Container%20Diagram.png)

## Component diagram (Level 3)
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

## Code (Level 4)

![](https://github.com/EmirhanDemirci/Spotifree-RestApi/blob/master/spotifree/images/ERD%20Spotifree.png)