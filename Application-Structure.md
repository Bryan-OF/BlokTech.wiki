Ik heb mijn server gemaakt met JavaScript en Node.js. Om verzoeken van een client te verwerken, gebruik ik Express.js. Voor de database gebruikte ik MongoDB met Mongoose.js. Ik gebruikte ook andere bibliotheken zoals cors, dotenv, ejs en multer.

Om mijn server te structureren heb ik het MVC-patroon gevolgd. Routes worden opgeslagen in de map "routes", modellen in de map "models" en views in de map "views".

Wanneer een cliënt een verzoek stuurt, wordt dit verzoek verwerkt door de routers en controllers van Express.js. De gegevens die van de client naar de server worden gestuurd, worden gevalideerd om alleen geldige gegevens in de database op te slaan. Dit zorgt ervoor dat de database niet wordt vervuild met ongeldige gegevens.