## Tasks

1. Een werkende filter systeem

## Tools
Om de initiatieven te kunnen filteren heb ik gebruik gemaakt van JS

## Code


#### Javascript

Met domcontentloaded zorg ik ervoor dat de functie alleen werkt zodra de html document volledig is geladen

```
document.addEventListener("DOMContentLoaded", function () {
```

hier selecteer ik alle li elementen binnen de element met de ID "filterButtons" en daarna selecteer ik alle elemenenten met een card class binnen een element met de id "initiatieven"

```
const filterButtons = document.querySelectorAll("#filterButtons li");

const cards = document.querySelectorAll("#initiatieven .card");

```
de foreach loop zorgt ervoor dat er voor elke filter knop een event listener van de "click" event wordt toegevoegd

```
 filterButtons.forEach(button => {
      button.addEventListener("click", function () {
```

Eerst haal ik de waarde van data-filter op van de geselecteerde knop.

```
const filterValue = this.getAttribute("data-filter");         
```
hier wordt de active class in of uitgeschakeld zo is het duidelijk of een knop actief is of niet
```
this.classList.toggle("active");
```
Ik maak een array active filters (collectie van items met soort gelijke data types)

De array selecteert alle elementen met een active class. de map functie gebruik ik om de waarde van data-filter uit elke element te halen. 

```
const activeFilters = Array.from(document.querySelectorAll("#filterButtons li.active")).map(filter => filter.getAttribute("data-filter"));

```
Als laatst voeg ik een event listener voor de filterknoppen toe: Hier ga ik door elke kaart en haal ik de waarde van de data category op. Dan kijk ik of alle kaarten zichtbaar zijn en/of een bepaalde categorie en op basis van dit is de display op block of none
```

            cards.forEach(card => {
                const cardCategory = card.getAttribute("data-category");
                const shouldDisplay = activeFilters.includes("all") || activeFilters.includes(cardCategory);

                card.style.display = shouldDisplay ? "block" : "none";
            });
        });
    });
});

```