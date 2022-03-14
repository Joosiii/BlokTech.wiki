Welkom op de wiki van Joost Verweijen, in deze wiki leg ik mijn proces binnen de individuele opdracht van Blok Tech vast, namelijk het ontwikkelen van een feature van een matching-applicatie.

# Concept

## Ideas & Concept
Een matching app voor mensen met huisdieren, waarin je een profiel kan aanmaken op basis van je huisdier en met elkaar kan matchen. Match eerst met een huisdier voordat je de persoon erachter kan zien, en misschien vind je wel de liefde van je leven.

## Feature
Het aanmaken van een profiel voor je huisdier in combinatie met een persoonlijk profiel. 

## Job Stories
- Wanneer ik voor het eerst de app binnenkom, wil ik een profiel aanmaken voor mij en mijn huisdier, zodat wij zichtbaar zijn voor andere gebruikers.
- Wanneer ik op zoek wil gaan naar matches, wil ik voorkeuren instellen, zodat het meer kans van slagen heeft.
- Wanneer ik door potentiële matches heen wil kijken, wil ik genoeg informatie over de andere profielen krijgen, zodat ik hier mijn keuzes op kan baseren.
- Wanneer ik gematcht ben met een huisdier, wil ik zien aan welk persoon het huisdier is gekoppeld, zodat ik verder kan kijken of het een goede match is.
- Wanneer ik met een persoon gematcht ben, wil ik kunnen chatten met deze persoon, zodat ik deze beter kan leren kennen en eventueel kan afspreken.

## Requirement List
- De gebruiker moet kunnen inloggen
- De gebruiker moet een gepersonaliseerd profiel kunnen maken
- De gebruiker moet een huisdier profiel kunnen bijvoegen
- De gebruiker moet andere profielen kunnen bekijken en genoeg informatie kunnen verkrijgen over het huisdier
- De gebruiker moet andere profielen kunnen liken of disliken
- De gebruiker moet na het liken van een huisdier de rest van het profiel onthuld zien worden
- De gebruiker moet kunnen chatten met matches
- De gebruiker moet ten alle tijden zijn voorkeuren kunnen aanpassen

## Interface
![image](https://user-images.githubusercontent.com/82580473/158087111-1d21f5e6-0f44-4abb-b1aa-0a169e222bba.png)
Link naar wireflow: https://miro.com/app/board/uXjVOIa3xLI=/

## Design & Styling

## Progressive Enhancement
Als Progressive Enhancement wil ik graag een 'drag and drop' systeem rondom het uploaden en ordenen van de foto's op de profielpagina maken. Zo zou je de foto's op de goeie volgorde kunnen uploaden, maar wellicht ben je vervolgens niet tevreden met de volgorde. Dit wil ik gaan 'enhancen' door de gebruiker de mogelijkheid te geven om de gewenste foto naar de goede plek in de orde te kunnen slepen.

# Configuration

## Version Control

## Text Editor

## Command Line

## Coding Standards

## Linters

## Deployment

# Server-Side

## Templating Engine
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

## Database Structure

# Client-Side

## JavaScript concepts

## Components

# Meta

## Feedback

## Progress

## Recources
https://github.com/cmda-bt/be-course-21-22

https://stackoverflow.com/questions/1070760/javascript-href-vs-onclick-for-callback-function-on-hyperlink

https://www.bezkoder.com/node-js-upload-multiple-files/

https://javascript.plainenglish.io/javascript-drag-and-drop-with-backend-interactivity-90f5ed68e576