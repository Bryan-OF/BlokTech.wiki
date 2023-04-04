# Wat is een API?
Een API (Application Programming Interface) stelt programma's in staat om met elkaar te communiceren en informatie uit te wisselen. Veel API's zijn open source, wat betekent dat je ze kunt implementeren en gebruik kunt maken van bestaande software en diensten zonder deze volledig te begrijpen. Dit bespaart tijd en moeite, omdat je geen nieuwe oplossingen hoeft te ontwikkelen en in plaats daarvan bestaande API's kunt gebruiken.

## Waar vind je API's?
Goede bronnen voor het vinden van API's zijn [GitHub Public APIs](https://github.com/public-apis/public-apis) en [mozilla.org](https://www.mozilla.org/nl/), waar je verschillende openbare en gemakkelijk te gebruiken API's kunt vinden die door ontwikkelaars wereldwijd worden gebruikt.

## Gekozen API
Voor mijn project wilde ik gebruikers de mogelijkheid geven om hun favoriete videogames op te slaan, zodat ze hun collectie snel en gemakkelijk konden bekijken en beheren. Na wat onderzoek vond ik de Steam Web API documentatie een veelbelovende optie, omdat deze API ontwikkelaars toegang geeft tot een schat aan informatie over videogames, zoals titels en beschrijvingen.

Vanwege mijn beperkte ervaring en tijdsbeperkingen besloot ik echter de Web API niet te implementeren. In plaats daarvan koos ik ervoor een eenvoudige opslagfunctie in mijn eigen applicatie te bouwen, waar gebruikers handmatig de gegevens van hun favoriete videogames konden aanklikken. Dit bleek een effectieve oplossing, omdat het de gebruikerservaring vereenvoudigde en de functionaliteit van de applicatie niet in gevaar bracht.

Ik heb dit gedaan door de Fetch functie te implementeren om uit mijn eigen opslagfunctie te pakken en het uit te werken voor mijn applicatie.

Hieronder vindt je de code die ik heb gebruikt voor mijn API