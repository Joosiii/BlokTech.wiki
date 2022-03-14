# Version Control
Ik heb mijn GitHub in de loop van de weken constant geprobeerd up-to-date te houden door gebruik te maken van git en de GitHub desktop-extensie, waarmee ik dus ook mijn version control heb verzorgd. Ik zal beide methodes hieronder uitleggen en de voor- en nadelen ervan benoemen.

## Git
De originele manier om je werk naar GitHub te pushen is via git. Git maakt gebruik van een zogenaamde bash, wat een CLI (Command Line Interface) is, waarmee je via verschillende commands je bestanden kan pushen.

Ten eerste heb ik een Windows laptop, dus moest ik eerst de [GIT Bash](https://gitforwindows.org/) downloaden en hiermee connecten met mijn GitHub.

Om te beginnen moet je naar het goede pad navigeren binnen je systeem. 
```
$ cd /GoedeMap
```
Wanneer je voor de eerste keer wilt pushen begin je met:
```
$ git init
```
Vervolgens voeg je de bestanden toe:
```
$ git add .
```
Dan maak je een commit aan met een message erbij:
```
$ git commit -m 'Message'
```
Hierna connect je git met GitHub, als je dit nog niet eerder gedaan hebt:
```
$ $ git remote add origin <URL van Github>
```
Tot slot push je naar GitHub:
```
$ git push origin master
```

Deze manier van pushen is fijn te gebruiken, mits je deze paar stappen wel uit je hoofd weet. Het is onhandig om deze elke keer opnieuw op te moeten zoeken, al krijg je het na een paar keer wel onder de knie. Verder kan de CLI misschien wat onduidelijk zijn, en is het wel wat onhandig dat je telkens weer naar de goede map moet navigeren.

## GitHub Desktop
Vanaf het moment dat ik wist dat deze extensie bestond ben ik deze gelijk gaan gebruiken. GitHub Desktop is wat overzichtelijker dan Git, aangezien dit geen CLI is en dus wat duidelijker is, aangezien er gewoon verschillende knoppen zijn die aangeven wat je moet doen. Ook zie je precies de aanpassingen die sinds de vorige push gedaan zijn binnen je repository. 

GitHub Desktop spreekt eigenlijk wel voor zichzelf wanneer je wilt pushen, al moet je ten eerste wel even inloggen in je GitHub, al gaat dit ook erg makkelijk doordat je wordt omgeleid naar de website.
Je ziet al je changes staan in de changelog. Vervolgens vul een summary en een description in:\
![image](https://user-images.githubusercontent.com/82580473/158273771-e7e32ec0-ba94-4e96-8804-279bb13653ff.png)\
Vervolgens kan je je changes committen en je aangepaste branch publishen naar GitHub:
![image](https://user-images.githubusercontent.com/82580473/158274058-42930f8a-3230-47e1-b13c-4417cc05e31a.png)

Ik zie eigenlijk geen nadelen binnen GitHub desktop, behalve dat het misschien snel iets te makkelijk gaat en dat je per ongeluk iets verkeerds kan publishen, maar dit kan je oplossen door het vervolgens simpelweg niet te mergen met je goede branch.

## De .gitignore file
Wat cruciaal is bij het pushen naar je GitHub repository is een .gitignore-file. Hierin zet je de bestanden waarvan je niet wilt dat het publiek ze op GitHub kan zien, en dus enkel op jouw systeem blijven staan. Twee goede voorbeelden hiervan zijn:
- Je **node-modules** map, dit zijn zoveel bestanden, en deze zijn niet van belang om naar GitHub te pushen. Wanneer een andere gebruiker jouw repository bijvoorbeeld wilt clonen en de applicatie wilt gebruiken, kan deze met de simpele command `$ npm install` alle benodigde packets installeren.
- De **.env** file, deze bevat gevoelige informatie zoals je wachtwoord, je wilt niet dat deze verspreid staat op het internet en deze file moet dus zeker niet naar github worden gepusht.



