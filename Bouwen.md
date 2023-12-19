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
