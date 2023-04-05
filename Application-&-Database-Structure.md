## Server- en Clientstructuur
Ik heb mijn applicatie gebouwd met behulp van JavaScript en Node.js. Om verzoeken van een cliënt te verwerken, gebruik ik Express.js, een populair webtoepassingsframework voor Node.js.

## Applicatie
Mijn applicatie bestaat uit 2 pagina's:
1. **Homepagina**: Toont alle beschikbare Games
2. **Profile**: Toont de specifieke games die de gebruiker heeft gelikt. 

## Database Modellering
Ik maak gebruik van MongoDB, een NoSQL-database die gegevens opslaat in flexibele, JSON-achtige documenten die BSON worden genoemd. Ik gebruik twee databases genaamd "gameTogether-db" en "test", elk met een verzameling genaamd "likes". In de "likes"-verzameling sla ik informatie op over de likes die gebruikers geven aan de inhoud op mijn website, de ID van de inhoud en de ID van de gebruiker.

## Gegevenstypen
Op basis van de invoervelden in mijn toepassing gebruik ik de volgende gegevenstypen:

- ObjectID: voor unieke identificatoren in MongoDB, gebruikt als primaire sleutels om documenten te verwijzen.
- Number: voor numerieke invoer, zoals de ID van de inhoud en de ID van de gebruiker.

## Documentstructuur in MongoDB
Dit is een voorbeeld van hoe mijn document in de "likes"-verzameling er als uit ziet:

```
{
    "_id": ObjectId("507f1f77bcf86cd799439011"),
    "gameId": 1,
    "userId": 1
}
```