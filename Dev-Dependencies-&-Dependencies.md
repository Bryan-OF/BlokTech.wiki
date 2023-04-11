## Dependencies
Dependencies verwijzen naar externe bibliotheken van modules die nodig zijn voor de goede werking van uw softwareproject. Ze bevatten code en functies die door anderen zijn gemaakt, waardoor je tijd bespaart en je je kunt concentreren op de unieke aspecten van je project.

## NPM (Node Package Manager)
NPM is een hulpmiddel voor het beheer van pakketten (codebibliotheken) binnen Node.js projecten. Het helpt je bij het ontdekken, installeren en updaten van versies van dependencies en dev dependencies die je project nodig heeft.

### Gebruikte pakketten:
- [cors](https://www.npmjs.com/package/cors): Middleware om Cross-Origin Resource Sharing (CORS) in Express toe te staan.
- [dotenv](https://www.npmjs.com/package/dotenv): Module voor het toepassen van omgevingsvariabelen uit een .env-bestand in een Node.js bestand.
- [ejs](https://www.npmjs.com/package/ejs): Engine voor het renderen van dynamische HTML-pagina's met Node.js.
- [express](https://expressjs.com/): Framework systeem voor Node.js, voor het definiëren van routes, HTTP-verzoeken en responsen, en het toepassen van middleware.
- [mongodb](https://www.npmjs.com/package/mongodb): Module om verbinding te maken met een MongoDB-database in Node.js.
- [mongoose](https://www.npmjs.com/package/mongoose): Een MongoDB object-document mapper (ODM) voor eenvoudiger schema-validatie, query-bouw en beheer van MongoDB-documenten.
- [multer](https://www.npmjs.com/package/multer): Middleware voor het verwerken van multipart/form-data (zoals het uploaden van bestanden) in Express.

## Dev Dependencies
Dev Dependencies zijn specifieke dependencies die alleen nodig zijn tijdens de ontwikkeling van het project. Ze helpen bij het testen, controleren en formatteren van de code, maar zijn niet vereist om het project te laten werken in productie.

### Gebruikte pakketten:
- [Ejs-lint](https://www.npmjs.com/package/ejs-lint): Linter voor het controleren van de syntax en stijl van EJS-templates.
- [Nodemon](https://www.npmjs.com/package/nodemon): Tool om Node.js toepassingen automatisch opnieuw te laten starten bij wijzigingen in de code.
- [prettier](https://www.npmjs.com/package/prettier): Code formatter voor het automatisch opschonen en consistent maken van de code.

## NPM Scripts
NPM-scripts zijn opdrachten die kunnen worden uitgevoerd om specifieke taken uit te voeren in het project.

### Gebruikte scripts:
- `npm run start`: voert een command `start` uit de Node.js applicatie met nodemon.
- `lint:ejs`: Voer ejslint uit op alle EJS-bestanden.
- `format`: Controleer de code op naleving van Prettier-codeformatting.
