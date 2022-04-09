# Coding Standards
Door het gebruiken van Coding Standards zorg je ervoor dat je je code zo overzichtelijk en duidelijk mogelijk maakt door je te houden aan een aantal regels welke je jezelf of je team op kan leggen. Vooral wanneer je samenwerkt in een team zijn deze cruciaal, aangezien je zo elkaars code beter begrijpt en zonder al te veel moeite kan aanpassen. Ooit is er door een zekere programmeur, genaamd _Robert C. Martin_, een boek geschreven wat betreft deze richtlijnen, genaamd [Clean Code](https://www.oreilly.com/library/view/clean-code-a/9780136083238/). Hij kwam erachter dat om developing organisaties optimaal te laten functioneren deze standaarden van groot belang waren.

## My Standards
Ik heb mezelf dan ook een aantal standaarden opgelegd, om mijn code zo begrijpelijk en netjes mogelijk te maken.

### I. Keep It Simple
Houdt het zo simpel mogelijk, schrijf geen overbodige of te lange code. Het is dan ook belangrijk om je document netjes te houden. Verwijder zo snel mogelijk code die niet meer nodig is en houdt je code semantisch op orde. Zo is je code een stuk overzichtelijker voor jezelf, wat natuurlijk efficiënter werken is, en is het begrijpelijker voor anderen die je code lezen.

### II. Logical Variables
Het is belangrijk om je variabelen logische namen mee te geven, zodat je nooit hoeft te gaan puzzelen waar een variabele vandaan komt en wat deze eigenlijk doet. Het gebruik van bijvoorbeeld afkortingen is dan ook afgeraden, je kan beter volledig uitschrijven wat de variabele inhoudt. Hetzelfde geldt voor het benamen van id's of classes. Gebruik dus niet: `const pg1 = 13` maar `const PriemGetal1 = 13`.

### III. Comment Code
Om aan jezelf en aan anderen duidelijk te maken wat voor code je schrijft en wat de functie is van de code, is het belangrijk om comment codes toe te voegen binnen je code. Een voorbeeld van een stukje comment code:
```
// Declare variable of three
const three = 1 + 2;
```
Ook kan het schrijven van comments voordat je een bepaald stukje code gaat schrijven je helpen om er sneller uit te komen hoe deze code eruit moet komen te zien.

### IV. Sources
Wanneer ik iets maak op basis van een internetbron, wat vaak het geval is bij coderen, moet de bron erbij genoteerd worden. Het is natuurlijk belangrijk dat je zelf weet wat je gecodeerd hebt, maar mocht het te lastig zijn om uit te leggen kan je altijd nog naar de erbij genoteerde bron verwijzen.

### V. Keep It Secure
Wanneer je aan een open source project via GitHub werkt, moet je ervoor zorgen dat er geen gevoelige informatie op het openbare internet terecht komt. Ik moet dan ook goed oppassen wat ik naar GitHub push; geen persoonlijke informatie, wachtwoorden etc. Een cruciaal aspect hiervoor is het gebruiken van de `.gitignore` file. Hierin kan je bestandsnamen neerzetten die absoluut niet naar GitHub gepusht mogen worden. Een goed voorbeeld in dit project is de `.env` file, waarin het wachtwoord en de gebruikers naam van de database van te vinden is.