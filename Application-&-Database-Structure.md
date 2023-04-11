## Server- en Clientstructuur
Ik heb mijn applicatie gebouwd met JavaScript en Node.js, om snel een client applicatie te renderen met behulp van Express.js - een web rendering framework voor Node.js.

## Applicatie
Mijn applicatie bestaat uit twee pagina's:
1. **Homepagina**: Hier vind je alle beschikbare spellen.
2. **Profile**: Op deze pagina staat welke specifieke spellen de gebruiker geliket heeft.

## Database Modellering
Ik gebruik MongoDB, een NoSQL database die gebruikersinformatie opslaat in flexibele JSON documenten die gecodeerd zijn met BSON. Er is één database, "gameTogether-db", met een enkele verzameling "likes". Binnen deze verzameling bevinden zich details over gebruikersinteractie op de website, inclusief de ID van de games en de ID van de gebruikers.

## Gegevenstypen
Op basis van de invoervelden in mijn toepassing gebruik ik de volgende gegevenstypen:

- ObjectID: voor MongoDB unieke identifiers, gebruikt als primaire sleutel voor het ophalen van documenten.
- Number: Gebruikt voor numerieke invoer zoals het ID van het object en de gebruikers-ID.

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
Wij maken gebruik van EJS (Embedded JavaScript) templates voor de weergave van gegevens uit de database binnen applicaties.