# Components
Met JavaScript is het mogelijk om een zogenaamde Progressive Enhancement toe te passen binnen je applicatie. Dit houdt in dat je door middel van JavaScript code de gebruikerservaring prettiger maakt dan wanneer de JavaScript uit staat. Verder is het ook mogelijk om een [API (Application Pragramming Interface)](https://nl.wikipedia.org/wiki/Application_programming_interface) toe te voegen aan je applicatie, waarmee je externe data van het internet afhaalt en verwerkt in jouw eigen website. 

## Progressive Enhancements
Ik heb binnen mijn applicatie dus ook een aantal van deze Progressive Enhancements toegevoegd, die naar mijn mening de gebruikerservaring positief beinvloeden. Hieronder zal ik ze stuk voor stuk beschrijven en laten zien.

### Shared Profile View
Mijn applicatie werkt met een gedeeld profiel van de gebruiker en zijn of haar huisdier. Ik wilde graag deze twee profielen apart laten zien via een gescheiden interface. Ik heb er door middel van JavaScript voor gezorgd dat er twee icoontjes bovenaan het scherm te vinden zijn waar de gebruiker op kan klikken om te switchen van het gebruiker-profiel naar het huisdier-profiel.

Zo ziet het eruit met JavaScript uitgeschakeld:\
![image](https://user-images.githubusercontent.com/82580473/159189001-c7cc0e2c-abe3-449e-85d2-f572198801e9.png)

Zo ziet de Progressive Enhancement eruit:\
![image](https://user-images.githubusercontent.com/82580473/159188987-5ad0b5d6-1137-4c9f-89db-7aa5cf209309.png)
![image](https://user-images.githubusercontent.com/82580473/159188992-ef80e86b-a079-42b5-9ab7-56d11c3e2bc3.png)

Dit geldt naast de maak-profiel-pagina natuurlijk ook voor de profiel-pagina zelf.

Zo ziet het eruit met JavaScript uitgeschakeld:\
![image](https://user-images.githubusercontent.com/82580473/159189496-d38dce45-462b-4074-b2d8-ae2a1f725f38.png)

Zo ziet de Progressive Enhancement eruit:\
![image](https://user-images.githubusercontent.com/82580473/159189470-a3e74170-662f-431a-a92a-a8c5832d9513.png)
![image](https://user-images.githubusercontent.com/82580473/159189465-250b870b-e7eb-4ff0-a17c-a7e42c73a5f0.png)

### Foto Upload Preview
Mijn originele plan was om een Progressive Enhancement rondom geüploade foto's te maken. Helaas is het me niet gelukt om de back-end rondom foto's uploaden voor elkaar te krijgen, dus is de foto upload optie die nu in mijn applicatie zit een soort dummy-functie. Desalniettemin heb ik toch door middel van JavaScript een soort preview in mijn applicatie verwerkt, waarmee de gebruiker gelijk de foto kan zien die hij/zij zojuist heeft geüpload.

Zo ziet het eruit met JavaScript uitgeschakeld:\
![image](https://user-images.githubusercontent.com/82580473/159189542-af08ab96-059c-4f89-95a8-f66d4142eb66.png)

Zo ziet de Progressive Enhancement eruit:\
![image](https://user-images.githubusercontent.com/82580473/159189525-fc3d4391-3dcf-4196-b989-174e73efa5df.png)

### Pre-Checked Checkboxes when editing
Ook wil ik de gebruiker een betere ervaring bieden bij het bewerken van het profiel. Wanneer het profiel voor het eerst wordt aangemaakt krijgt de gebruiker een aantal opties omtrent interesses door middel van checkboxes. Nu is het zonder JavaScript niet mogelijk om vervolgens dezelfde checkboxes weer in te schakelen bij het bewerkscherm van het profiel, maar ik heb met JavaScript code ervoor gezorgd dat dit nu wel het geval is.

Zo ziet het eruit met JavaScript uitgeschakeld:\
![image](https://user-images.githubusercontent.com/82580473/159189721-ce704c10-b138-4a7e-9f55-9736a1065122.png)

Zo ziet de Progressive Enhancement eruit:\
![image](https://user-images.githubusercontent.com/82580473/159189704-5c5f09b5-6b5c-4068-b65d-77a0b03523e1.png)

### Active States
Tot slot heb ik via JavaScript door middel van `addclasslist` active states toegevoegd aan mijn navbar en aan de profile-switchers. Standaard is de opacity maar 0.5, maar wanneer de class active wordt toegevoegd aan een icoontje wanneer je op de hieraan gekoppelde pagina bent verandert de opacity naar 1.

Zo ziet het eruit met JavaScript uitgeschakeld:\
![image](https://user-images.githubusercontent.com/82580473/162624898-f7f2f8b6-ae45-4d5e-a04e-f9379f36620d.png)

Zo ziet de Progressive Enhancement eruit:\
![image](https://user-images.githubusercontent.com/82580473/162624825-3b31a9c8-99c3-49c2-8431-e39589140e08.png)

## API's
Om te beginnen ben ik wat onderzoek gaan doen naar verschillende API's die ik eventueel zou kunnen gebruiken. Je hebt twee verschillende soorten API's, Web API's en Third Party API's. Het verschil tussen deze twee is dat je via Web API's vooral ruwe data ophaalt, welke dan in een grote online lijst staat genoteerd. Bij gebruik van Third Party API's heb je ook de mogelijkheid om functionaliteiten van dus 'derde partijen' op te halen en te implementeren in je applicatie. Zo werken deze als een soort extensies voor JavaScript, aangezien je hiermee functies erbij kan halen die niet origineel kan gebruiken. 

In mijn applicatie gaat het natuurlijk allemaal om het aanmaken van je profiel. Door het gebruik van API's kan je de User Experience verbeteren en vergemakkelijken, en ik kan dit het beste doen binnen het formulier van 'makeprofile'/'edit'. Zo bestaan er API's die alle data van alle landen van de wereld bevatten, welke je dus vervolgens makkelijk kan ophalen en in een lijst kan stoppen zodat de gebruiker zijn/haar land kan opzoeken in de lijst en niet uit hoeft te typen. Ook zou er bijvoorbeeld een lijst met verschillende rassen van verschillende dieren in gezet kunnen worden, al is dit dan weer wat lastiger te implementeren aangezien je dit dan voor veel verschillende dieren moet doen, en misschien niet elk dier heeft een API tot de beschikking. Een voorbeeld hiervan is deze [hondenrassen API](https://dog.ceo/dog-api/documentation/).

De eerder genoemde ideeën zijn uit te voeren via Web API's, maar ik ben ook gaan kijken naar een mogelijkheid voor een Third Party API. Ik had origineel het idee om de gebruiker meerdere foto's te laten uploaden, alleen later bleek dat te moeilijk haalbaar te zijn met mijn kennis over JavaScript en NodeJS. Ik had echter wel erover nagedacht welke Third Party API ik eventueel hieraan zou kunnen toevoegen om de UX te verbeteren. Ik kwam uit op de zogenaamde [Drag And Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API), waarmee je elementen kan slepen en verwisselen van plek. Dit had ik toe kunnen voegen bij de foto's, waarmee de gebruiker gemakkelijk de volgorde van de foto's had kunnen aanpassen om deze te verslepen. Dit idee lag helaas niet binnen mijn kunnen in dit stadium, en ik heb besloten om geen Third Party API te implementeren.

### Implementation
Ik heb dan ook gebruik gemaakt van een Web API in mijn applicatie. Ik heb ervoor gekozen om een API in het profiel-maak-formulier te verwerken, namelijk de [REST Countries API](https://restcountries.com/). Deze API bevat een lijst van alle officiële landen wereldwijd, en ik gebruik deze om de gebruiker zijn/haar land van herkomst te laten kiezen uit een drop-down keuze element.\
Deze ziet er als volgt uit:\
![image](https://user-images.githubusercontent.com/82580473/159189906-87d03ce9-d836-4223-b297-0704f6b1d280.png)

Door middel van de functie `fetch` kan de data uit deze API worden opgehaald en worden geplaatst als opties in het formulier, ik heb dit als volgt gedaan:
```
 fetch('https://restcountries.com/v2/all').then(res => {
        return res.json();
    }).then(countries => {
        let output = "";
        countries.forEach(country => {
            output += `<option>${country.name}</option>`;
        });
        CountryDropdown.innerHTML = output;
    }).catch(err => {
        console.log(err);
    });
```
Wanneer je deze functie vervolgens laat uitvoeren bij het document is de API geïmplementeerd in de applicatie!