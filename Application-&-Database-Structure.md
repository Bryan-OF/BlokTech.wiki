## Server- en Clientstructuur
Ik heb mijn applicatie gebouwd met behulp van JavaScript en Node.js. Om verzoeken van een cliënt te verwerken, gebruik ik Express.js, een populair webtoepassingsframework voor Node.js.

## Applicatie
Mijn applicatie bestaat uit 2 pagina's:
1. **Homepagina**: Hier worden alle beschikbare games getoond.
2. **Profile**: Deze pagina toont de specifieke games die de gebruiker geliket heeft.

## Database Modellering
Ik maak gebruik van MongoDB, een NoSQL-database die gegevens opslaat in flexibele, JSON-achtige documenten die BSON worden genoemd. Er is één database, "gameTogether-db", met een enkele verzameling "likes". In deze verzameling worden gegevens opgeslagen over de likes die gebruikers aan de inhoud op de website geven, inclusief de ID van de games en de ID van de gebruiker.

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

## Technologieën
We gebruiken EJS (Embedded JavaScript) templates om data uit de database te presenteren in de applicatie.