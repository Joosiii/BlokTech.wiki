# Linters
Een 'Linter' is een extensie die je binnen je repository kan instellen, welke je code analyseert en daarmee zoekt naar errors, bugs en verbeteringen hierbinnen. De eerste linter werd ooit uitgevonden door Stephen C. Johnson in 1978, en was bedoelt om errors te herkennen binnen de programmeertaal 'C', maar tegenwoordig is er voor elke taal wel een linter ontwikkeld. _[Bron](https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it)_

Binnen mijn project zou ik een linter kunnen gebruiken voor bijvoorbeeld CSS of JavaScript. Met betrekking op CSS kan er gebruikt gemaakt worden van [SCSS Lint](https://github.com/sds/scss-lint), waarmee je voorkeuren kan aangeven naar wat voor fouten er gezocht moet worden binnen je stylesheets. Wanneer er zo'n fout gevonden is zal deze gerapporteerd worden naar de console en gemarkeerd worden, waarmee je dus gemakkelijk ziet welke fouten je moet oplossen. 

Ik wil echter aan de slag gaan met een JavaScript linter, waar er ook meerdere van bestaan; twee van de meest populaire zijn [JSLint](https://www.jslint.com/) en [ESLint](https://eslint.org/). JSLint is hierin een stuk toegankelijker voor beginners, en is dan ook gemakkelijk in te stellen. Een nadeel hiervan is dan weer dat dit ten koste gaat van het aanbod aan 'customization' van de linter. ESLint heeft hiertegenover veel customization, maar is dan weer iets lastiger om als beginner te begrijpen.

## ESLint
Aangezien deze werd aangeraden vanuit de lessen, en deze het meest veelzijdig is, ga ik aan de slag met ESLint. Je begint met het installeren van de package van ESLint.
```
npm install eslint --save-dev
```
Vervolgens ga je een configuratie bestand aanmaken, begin met de volgende command:
```
npm init @eslint/config
```
Hierna moet je een aantal stappen doorlopen en opties kiezen in de terminal, ik heb gekozen voor de volgende opties:
![image](https://user-images.githubusercontent.com/82580473/162619394-53ee0c4d-f931-4635-ae37-41892ca7188b.png)\
Ik heb hierbij gekozen voor de style guide van 'standard', ik heb de opties vergeleken, en vond deze het beste bij mijn project passen.\
![image](https://user-images.githubusercontent.com/82580473/162619446-f9080f18-1725-4d7d-8a92-88bdd58f1632.png)

Je kan ook een aantal verschillende 'rules' meegeven aan eslint, bijvoorbeeld het checken van het door elkaar halen van dubble quotes en single quotes.
Om het uit te testen heb ik vervolgens een rule toegevoegd aan het configuratie bestand, welke controleert of semicolonnen correct geschreven zijn.
```
rules: {
    semi: [2, 'always']
}
```
De twee hierin geeft aan dat ESLint errors moet meegeven, in plaats van een waarschuwing (1) of het uitzetten van de regel (0).

Hierna kan je de linter runnen met de volgende command:
```
npx eslint <bestandsnaam>
```
Het is me helaas niet helemaal gelukt om de linter helemaal correct aan de praat te krijgen, aangezien ik wanneer ik de command uitvoer een hele grote lijst met errors krijg die niet helemaal lijken te kloppen.

