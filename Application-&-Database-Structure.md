## Server- en Clientstructuur
Ik heb mijn applicatie gebouwd met behulp van JavaScript en Node.js. Om verzoeken van een cliënt te verwerken, gebruik ik Express.js, een populair webtoepassingsframework voor Node.js. Ik heb de server gestructureerd volgens het Model-View-Controller (MVC) patroon, met routes opgeslagen in de map "routes", modellen in de map "models" en views in de map "views".

## Cliënt-Serverstroom
In mijn toepassing werkt de cliënt-serverstroom als volgt:

De cliënt stuurt een verzoek naar de server via een API-oproep.
De server verwerkt het verzoek met behulp van Express.js routers en controllers.
De server haalt de benodigde gegevens op of manipuleert deze, waarbij de gegevens worden gevalideerd om te zorgen dat ze geldig zijn en vrij van schadelijke inhoud.
De server stuurt een reactie terug naar de cliënt, meestal in de vorm van JSON-gegevens.
De cliënt verwerkt de reactie en werkt de gebruikersinterface dienovereenkomstig bij.

## Database Modellering
Ik maak gebruik van MongoDB, een NoSQL-database die gegevens opslaat in flexibele, JSON-achtige documenten die BSON worden genoemd. Ik gebruik twee databases genaamd "gameTogether-db" en "test", elk met een verzameling genaamd "likes". In de "likes"-verzameling sla ik informatie op over de likes die gebruikers geven aan de inhoud op mijn website, de ID van de inhoud en de ID van de gebruiker.

## Gegevenstypen
Op basis van de invoervelden in mijn toepassing gebruik ik de volgende gegevenstypen:

- ObjectID: voor unieke identificatoren in MongoDB, gebruikt als primaire sleutels om documenten te verwijzen.
- Number: voor numerieke invoer, zoals de ID van de inhoud en de ID van de gebruiker.

## Documentstructuur in MongoDB
Dit is een voorbeeld van hoe mijn document in de "likes"-verzameling er als uit ziet:

{
    "_id": ObjectId("507f1f77bcf86cd799439011"),
    "gameId": 1,
    "userId": 1
}
