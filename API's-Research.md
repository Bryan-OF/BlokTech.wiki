# Wat is een API?
Een API (Application Programming Interface) stelt programma's in staat om met elkaar te communiceren en informatie uit te wisselen. Veel API's zijn open source, wat betekent dat je ze kunt implementeren en gebruik kunt maken van bestaande software en diensten zonder deze volledig te begrijpen. Dit bespaart tijd en moeite, omdat je geen nieuwe oplossingen hoeft te ontwikkelen en in plaats daarvan bestaande API's kunt gebruiken.

## Waar vind je API's?
Goede bronnen voor het vinden van API's zijn [GitHub Public APIs](https://github.com/public-apis/public-apis) en [mozilla.org](https://www.mozilla.org/nl/), waar je verschillende openbare en gemakkelijk te gebruiken API's kunt vinden die door ontwikkelaars wereldwijd worden gebruikt.

## Gekozen API
Voor mijn project wilde ik gebruikers de mogelijkheid geven om hun favoriete videogames op te slaan, zodat ze hun collectie snel en gemakkelijk konden bekijken en beheren. Na wat onderzoek vond ik de Steam Web API documentatie een veelbelovende optie, omdat deze API ontwikkelaars toegang geeft tot een schat aan informatie over videogames, zoals titels en beschrijvingen.

Vanwege mijn beperkte ervaring en tijdsbeperkingen besloot ik echter de Web API niet te implementeren. In plaats daarvan koos ik ervoor een eenvoudige opslagfunctie in mijn eigen applicatie te bouwen, waar gebruikers handmatig de gegevens van hun favoriete videogames konden aanklikken. Dit bleek een effectieve oplossing, omdat het de gebruikerservaring vereenvoudigde en de functionaliteit van de applicatie niet in gevaar bracht.

Ik heb dit gedaan door de Fetch functie te implementeren om uit mijn eigen opslagfunctie te pakken en het uit te werken voor mijn applicatie.

## Hieronder vindt je de code die ik heb gebruikt voor mijn Fetch API:
```ruby
// This function is executed when the DOM is loaded
document.addEventListener("DOMContentLoaded", function () {
  // Find all 'game-form' elements and attach a submit event listener
  const gameForms = document.querySelectorAll(".game-form");
  gameForms.forEach((form) => {
    form.addEventListener("submit", function (event) {
      event.preventDefault();
      const button = event.target.querySelector("button");
      const gameId = button.dataset.gameId;
      const userId = button.dataset.userId;
      if (button.classList.contains("add-button")) {
        like(gameId, userId);
      } else if (button.classList.contains("remove-button")) {
        const likeId = button.dataset.likeId;
        unlike(likeId, userId);
      }
    });
  });
});

// Adds a liked to a game to profile
function like(gameId, userId) {
  // Send a POST-request to the server with the game-id and the user-id
  fetch(`/like`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ gameId, userId }),
  })
    .then((response) => {
      if (!response.ok) {
        throw new Error("Network response was not ok");
      }
      // Reload the page to see the updated like
      window.location.reload();
    })
    .catch((error) => {
      console.error("There was a problem with the fetch operation:", error);
    });
}

// Removes a liked from profile
function unlike(likeId, userId) {
  fetch(`/unlike`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ likeId, userId }),
  })
    .then((response) => {
      if (!response.ok) {
        throw new Error("Network response was not ok");
      }
      // Reload the page to see the updated like
      window.location.reload();
    })
    .catch((error) => {
      console.error("There was a problem with the fetch operation:", error);
    });
}
```

## De code werkt als volgt:
`1.` Wachten tot de pagina is geladen: Wanneer de DOM (Document Object Model) volledig is geladen, wordt de eventlistener (DOMContentLoaded) uitgevoerd. Deze zorgt ervoor dat de rest van de code pas wordt uitgevoerd nadat de pagina is geladen.

`2.` Zoeken naar 'game-form' elementen: De code zoekt op de pagina naar elementen met de klasse 'game-form'.

`3.` Actie bij indienen van formulier: Wanneer een gebruiker een 'game-form' formulier indient, wordt de bijbehorende actie uitgevoerd zonder de pagina te vernieuwen.

`4.` Gegevens ophalen: De code haalt de 'gameId' en 'userId' gegevens op van de ingediende knop.

`5.` Functies 'like' of 'unlike': Afhankelijk van de klasse van de knop ('add-button' of 'remove-button') voert de code de 'like'- of 'unlike'-functie uit.

`6.` 'Like' of 'unlike' verzenden: De 'like'- of 'unlike'-functies sturen informatie naar de server met behulp van de 'fetch'-methode. Deze methode verstuurt 'POST'-verzoeken met de 'gameId', 'userId

`7.` De pagina wordt herladen door de 'window.location.reload()' zodat de veranderingen meteen te zien zijn.