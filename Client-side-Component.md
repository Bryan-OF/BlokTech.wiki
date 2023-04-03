Ik heb client-side progressive enhancement toegepast om de gebruikerservaring van mijn project te verbeteren. Gebruikers kunnen nu spellen toevoegen aan hun account, ze bekijken in hun profiel en, indien gewenst, de spellen verwijderen uit hun account, dankzij mijn client-side JavaScript.

## Progressive enhancement
Ik heb client-side progressive enhancement toegepast om de gebruikerservaring van mijn project te verbeteren. Gebruikers kunnen nu spellen toevoegen aan hun account, ze bekijken in hun profiel en, indien gewenst, de spellen verwijderen uit hun account, dankzij mijn client-side JavaScript.

## JavaScript
Ik heb slechts één script.js bestand gemaakt om de client-side functionaliteit te creëren. De belangrijkste functies zijn like en unlike, die worden gebruikt om respectievelijk spellen toe te voegen of te verwijderen uit de favorieten van de gebruiker. Deze functies sturen een POST-verzoek naar de server met de vereiste gegevens (gameId, userId en likeId). Na succesvolle verwerking wordt de pagina opnieuw geladen om de bijgewerkte lijst met favorieten weer te geven.

## Welke ES6-functies pas ik toe?
In dit project maak ik gebruik van enkele ES6-functies zoals JSON.stringify voor het formatteren van objecten naar JSON-strings en de fetch API voor het ophalen van gegevens van de zelfgemaakte spellenlijst.

## HTML, EJS en CSS
Ik gebruik EJS-templates voor het genereren van dynamische HTML-pagina's, zoals index.ejs en profile.ejs. Deze bestanden bevatten de hoofdstructuur van de pagina's en gebruiken EJS-syntaxis om dynamisch gegevens in de pagina in te voegen, zoals een lijst met spellen of favoriete spellen van de gebruiker. De CSS-styling is vrij eenvoudig gehouden, aangezien de focus voornamelijk lag op het ontwikkelen van het project.

## Fallback
In het geval dat JavaScript is uitgeschakeld, werkt mijn applicatie nog steeds, maar de functionaliteit om spellen toe te voegen, te bekijken en te verwijderen uit een gebruikersaccount is op dat moment uitgeschakeld. Gebruikers kunnen nog steeds de basisfunctionaliteiten van de website gebruiken zonder JavaScript.
