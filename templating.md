# Templating Engine
Om efficiënt en gemakkelijk een grotere applicatie te bouwen is het belangrijk om gebruik te maken van een Templating Engine. Door middel van een templating engine is het mogelijk om bijvoorbeeld herhaaldelijk gebruikte componenten (zoals de header of de nav) vast te leggen in aparte bestandjes en deze met kortere stukjes code op elke pagina terug te kunnen laten komen. Ook kan je op deze manier beter omgaan met server-side data, wat met het gebruiken van een database van pas komt. Ik heb gekozen voor de Templating Engine genaamd EJS. Deze templating-taal is makkelijk in gebruik en heeft een eigen syntax die snel onder de knie te krijgen is.

De Templating Engine is daarnaast ook gemakkelijk te installeren. Begin met de volgende regel in te voeren in je Terminal:
```
npm install ejs
```

Vervolgens moet je aan Express laten weten dat je een Templating Engine gebruikt, dus voeg je de volgende regel code toe aan je app.js:
```
app.set('view engine', 'ejs');
```

Nu kan je je pagina's gaan creëren, zet deze in een mapje genaamd 'views'. Wanneer je een template-bestand wilt aanmaken voor bijvoorbeeld je header, zet je deze in de map 'includes' en link je deze in de file van de geprefereerde pagina.
```
<%- include('includes/header'); -%>
```
