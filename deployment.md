# Deployment
In de ontwikkelingsfase is het gemakkelijk om je applicatie te hosten via localhost, maar wanneer de app klaar is en zichtbaar moet worden voor een wat groter publiek dan alleen jezelf, moet deze gehost worden op een openbare server. Dit wordt ook wel 'deployment' genoemd.

## Services
Er zijn verschillende services die voor jou je app kunnen deployen, op basis van je map met bestanden wordt je applicatie gebouwd en opgeslagen en gehost op een server. Dit kan of een privé server zijn, of een regionale server in de buurt. Ik ben naar een aantal hosting services gaan kijken welke Node.js ondersteunen. Er zijn een aantal goede gratis services, maar uiteraard ook services met een 'montly subscription fee', die je in ruil hiervoor weer wat meer mogelijkheden aanbieden. Een goede betaalde service is [DigitalOcean](https://www.digitalocean.com/), welke de gebruiker een persoonlijke cloud infrastructuur aanbiedt. Het nadeel hieraan is dat het niet heel beginners-vriendelijk is, aangezien het best lastig is om zo'n infrastructuur op te zetten en te managen. Met services die een gratis plan aanbieden, als [Heroku](www.heroku.com) of [Google Cloud Services](https://cloud.google.com/) deploy je je applicatie op een cloud van de service zelf, welke werken via regionale servers. Ik zal voor dit project natuurlijk een gratis service uitkiezen.

## Heroku
Ik heb besloten om mijn app te gaan hosten via [Heroku](www.heroku.com). Met deze 'cloud platform as a service' maak je ten eerste een account aan.
Een van de grote voordelen van Heroku is dat het erg goed samen gaat met GitHub. Je kiest eerst een soort van 'plan' waarmee je aan de slag gaat, er is een gratis plan waarmee je een relatief kleine applicatie kan hosten via een regionale server, ideaal voor dit project dus. Vervolgens kan je je GitHub gaan linken aan je Heroku, waarna je de naam van je repository kan invoeren, zodat Heroku deze kan lezen en op basis hiervan je applicatie kan gaan bouwen.
Wanneer je GitHub repository is gelinkt ziet dat er als volgt uit:\
![image](https://user-images.githubusercontent.com/82580473/162579128-5b21dc52-df38-4cee-b61a-3cae194c4eb9.png)\
Vervolgens kan je de app gaan deployen, kies de geprefereerde branch uit en klik op de 'Deploy Branch' knop.\
![image](https://user-images.githubusercontent.com/82580473/162579184-6a4eae50-e9d0-4330-8a18-654f01d83725.png)\
Wanneer je dit gedaan hebt gaat Heroku je applicatie bouwen, en na een tijdje zal deze bereikbaar zijn met de eerder gekozen URL naam. Nog een voordeel aan Heroku is dat je een functie genaamd 'Automatic Deploys' kan inschakelen, hiermee zal Heroku elke keer wanneer je aanpassingen pusht naar de gekozen branch deze aanpassingen doorvoeren in de gehoste applicatie, zo hoef je dus niet elke keer wanneer je iets nieuws hebt gepusht je app opnieuw de deployen.\
![image](https://user-images.githubusercontent.com/82580473/162579316-e022c9f1-5586-47d9-ae05-500b23a21db8.png)\

Heroku heeft natuurlijk ook wat nadelen, zo werkt Heroku voor een schoolproject zoals deze prima, maar de opslagcapaciteit is relatief klein met 512MB, in vergelijking met andere gratis services. _[Bron](https://geshan.com.np/blog/2021/01/free-nodejs-hosting/#quick-comparison-of-free-node.js-hosting-services)_ Wanneer je op grotere schaal wilt gaan werken zal je een beter, maar natuurlijk ook duurder plan moeten aanschaffen.

Ook heb ik ervaren dat Heroku errors erg lastig op te lossen zijn. Toen ik de eerste keer ging deployen kwam ik aardig wat errors tegen, welke ten eerste niet duidelijk werden aangeduid op het scherm. Enkel het volgende bericht kwam dan in beeld:
![image](https://user-images.githubusercontent.com/82580473/162579524-c5a9dfa1-5ad5-44cb-8379-e1ae7e58aed5.png)\
Vervolgens moest je dus via de Terminal bij je Heroku logs zien te komen, waar vervolgens ook vaak een onduidelijk bericht uit kwam. Uiteindelijk heb ik toch alle errors op weten te lossen.

Zo moet je, om Heroku verbinding te laten maken met je database, zorgen dat je 'Config Vars' toevoegt in je settings, aangezien Heroku natuurlijk je `.env` file niet heeft. Hierin kan je vervolgens de variabelen die je in je `.env` file hebt staan declareren.\
![image](https://user-images.githubusercontent.com/82580473/162579655-31d14be6-5252-4187-b303-9faf657db89f.png)\

Hiernaast is het ook belangrijk dat je het stukje code voor de definiëring van je port aanpast voor Heroku, naast het portnummer die je voor de localhost gebruikt voeg je ook het volgende stukje code toe:
```
const port = process.env.PORT || 4000;
```

Ook is het nodig om een 'Procfile' toe te voegen, zodat Heroku weet hoe jouw applicatie gerund moet worden, hierin zet je de command die je gebruikt voor het opstarten van je server:
```
web: node app.js
```




