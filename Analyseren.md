Zoals bij [De opdracht](https://github.com/latoyaln/the-client-website/wiki#de-opdracht) vermeld ga ik aan de slag met de user story om de initiatieven te kunnen filteren. Ik heb gewerkt met de basis van de site van de vorige sprint. Hier had ik al gewerkt aan de styling van de website. Ook was er al een filter balk alleen werkte deze nog niet. Ik heb dus gekeken naar hoe ik deze kan laten werken tijdens de analyse fase.

Zo ben ik aan de slag gegaan met bijvoorbeeld de deeltaak UI Events. Waar ik heb geleerd verschillende event listeners toe te passen.

Voor het filter systeem ga ik gebruik maken van de event listener click, dit omdat ik wil dat zodra je clickt op een filter deze dan werkt.

Om hiermee te oefenen heb ik bij de deeltaak [UI events](https://latoyaln.github.io/fix-the-flow-ui-events/) diverse click events toegevoegd:

```
let frontend = document.querySelector('a:nth-of-type(1)');

frontend.addEventListener("click", function(){
  frontend.classList.toggle('onClick');
});
```

Hier zorg ik ervoor dat als je op frontend clickt de classlist onClick activeert. Deze class maakt het woord frontend vervolgens rood.

Eerst:
![Schermafbeelding 2023-12-14 om 3 50 32 PM](https://github.com/latoyaln/fix-the-flow-interactive-website/assets/76912011/f9f1a9e5-b0d6-44b0-9d1f-181b3f055d78)

Na click:
![Schermafbeelding 2023-12-14 om 3 50 39 PM](https://github.com/latoyaln/fix-the-flow-interactive-website/assets/76912011/030b0277-8df8-45b1-8dfe-6aa0d695050b)

### User Interface Design 

Ik heb gekeken naar mijn interactieve website en waar ik feedback, feedforward en progressive disclosure gebruik

![user interfaced](https://github.com/latoyaln/fix-the-flow-interactive-website/assets/76912011/0dff201e-e697-439b-af6f-bb6c36548203)

Bij feedback ziet de gebruiker dat je kan filteren. De feedback verteld de gebruiker waarop er gefilterd kan worden. Er zijn meerdere opties mogelijk. Bij feedforward is te zien dat de gebruiker op sport heeft geklikt. De feedforward verteld de gebruiker wat je kan verwachten als initiatief opties. De progressive disclosure geeft tenslotte de enige sport initiatief weer. Als de gebruiker geintresseerd is kan die op meer informatie klikken.
