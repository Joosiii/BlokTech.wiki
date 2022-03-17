# Command Line
Een Command Line Interface (CLI) is een Interface op basis van enkel tekst, welke aangestuurd kan worden door middel van commands. Ook binnen dit project moeten we veel werken met CLI's. Zo maak ik gebruik van de binnen Windows ingebouwde Terminal, de Terminal binnen Visual Studio Code en van de Git Bash.

## Verschillende Commands
Zo zijn er een hele boel bestaande commands, maar er zijn er een paar die frequent gebruikt worden.
- `cd` --> change directory, spreekt voor zich
- `cd ../` --> directory omhoog, spreekt voor zich
- `ls` --> list, geeft een list van de folders en documenten die zich bevinden in de huidige directory
- `ls -a` --> voegt hieraan ook de systeembestanden toe, bijvoorbeeld de `.git`
- `pwd` --> print working directory, laat zien welke directory je je op dat moment bevindt

De volgende commands zijn van toepassing op het gebruik van de Git Bash, en helpen je om bijvoorbeeld veranderingen te pushen naar GitHub.
- `git clone <url>` --> bestanden van git afhalen
- `git add` --> bestanden aan git staging toevoegen
- `git add .` --> alle veranderingen toevoegen
- `git commit -m "message"` --> veranderingen committen naar GitHub
- `git push` --> je 'commit' pushen naar GitHub
- `git pull` --> bestanden van je GitHub pullen

Ook zijn er nog een aantal commands die ik binnen de Terminal van Visual Studio Code heb uitgevoerd.
- `npm init` --> package.json aanmaken
- `npm install` --> installeert de pakketten in je package.json
- `npm start` --> startscript uitvoeren
- `node app.js` --> zo kan je ook je script uitvoeren, dit is de manier waarop ik het altijd gedaan heb