# Database Structure
Veel applicaties maken gebruik van een database, en uiteraard doen matching apps dat ook. Verschillende profielen, foto's, gegevens etc. worden van de server naar de database verstuurd en vice versa. Nu zijn er verschillende databases die je kan gebruiken in combinatie met je applicatie, denk hierbij aan bijvoorbeeld MySQL of Oracle. In dit project ga ik echter gebruik maken van de populaire MongoDB database.

## Set Up Database
Je kan ervoor kiezen om je database lokaal op te slaan, of om deze op de cloud op te slaan door middel van het gebruik van een externe service. Nu is die tweede optie het meest ideaal, en MongoDB heeft hier MongoDB Atlas voor. Het is in ieder geval noodzakelijk dat je ten eerste een Atlas account aanmaakt, deze stappen staan duidelijk uitgelijnd binnen de [betreffende website](https://www.mongodb.com/atlas/database).

Hiernaast moet je ook de mongo community shell installeren op je systeem. Ikzelf heb een Windows systeem, dus heb ik de stappen van de [MongoDB website](https://docs.mongodb.com/guides/server/drivers/) gevolgd om deze te installeren. Dit gaat via een Windows Installer pop-up die je duidelijk door alle stappen leidt.

Het laatste wat je nodig hebt ter voorbereiding op het instellen van je database, is de downloadbare user interface [MongoDB Compass](https://www.mongodb.com/products/compass), waarin je gemakkelijk je database kan instellen en beheren. Ook dit zal weer via een voor zichzelf sprekende Windows Installer pop-up gaan.

Wanneer je je Atlas account heb gemaakt kan je een nieuwe organisatie aanmaken, omdat we maar met een prototype-database werken kan dit gelukkig gratis, wanneer je dit als commerciële organisatie wilt moet je er uiteraard wat centen voor neerleggen. Vervolgens kan je een cluster gaan aanmaken, je doet dit door op de create-knop de drukken onder het kopje 'Database'.\
![image](https://user-images.githubusercontent.com/82580473/158495910-879eecdd-8544-4430-882d-b749d7c49ed9.png)\
Je gaat nu voor een Dedicated cluster, en krijgt een aantal settings die je kan aanpassen. Kies je geprefereerde cloud, geef de goede time-zone aan, en pas eventueel de naam van je nieuwe cluster aan. Uiteraard kies je voor de gratis Cluster Tier, en kies je de juiste MongoDB versie die je als het goed is al hebt gedownload.\
![image](https://user-images.githubusercontent.com/82580473/158496008-665be119-98b7-44b0-bf39-982f5146796e.png)\
Dit cluster kan je nu gaan connecten met je MongoDB Compass. Kies de knop 'Connect' en ga voor deze optie:\
![image](https://user-images.githubusercontent.com/82580473/158496348-2d92266a-f957-43ce-9617-bf3032c6afc6.png)\
Vervolgens kan je het volgende zinnetje kopiëren naar je Compass, en je database is geconnect!\
![image](https://user-images.githubusercontent.com/82580473/158496411-90ebff87-ef87-4d6b-9932-a9d5ee0fe2f3.png)

## Connect server to Database
Om je eigen server te gaan laten connecten met je database moet je ook een aantal stappen doorlopen. Ten eerste heb je een `.env` file nodig.
Om te laten zien hoe dit moet heb ik een [VOORBEELDenv](https://github.com/Joosiii/BlokTech/blob/master/VOORBEELDenv) aangemaakt die je kan kopiëren en personaliseren binnen je eigen file. Bekijk deze dan ook om te zien hoe dit eruit ziet. Vergeet uiteraard niet om deze file toe te voegen aan je `.gitignore`, voordat zo je wachtwoord op het vrije internet te vinden is.

Hierna zet je de volgende code ergens bovenin je app.js:
```
const {MongoClient} = require('mongodb');
const {ObjectId} = require('mongodb');

const db = null;
```
Om vervolgens te connecten met de database moet je een nieuwe functie opstellen in je file.
```
async function connectDB() {
    const uri = process.env.DB_URI;
    const client = new MongoClient(uri, {
        useNewUrlParser: true,
        useUnifiedTopology: true,
    });
    try {
        await client.connect();
        db = client.db(process.env.DB_NAME);
    } catch (error) {
        throw error;
    }
}
```
Hierna kan je nog aan de gebruiker meegeven bij het opstarten van de server, dat de database verbonden is.
```
connectDB().then(() => console.log('We have a connection to Mongo!'));
```

## Gebruik database
Nu je database verbonden is kan je deze gaan gebruiken! Je kan bijvoorbeeld een nieuwe document toevoegen aan de database met 
```
db.collection('name').insertOne();
```
of juist een document vinden om vervolgens in je template engine weer te geven
```
db.collection('name').findOne({query});
```
**Let op!** Aangezien het altijd even duurt tot een database geladen is, is het belangrijk dat je asynchrone functies gebruikt wanneer je hier iets mee doet. Zet dan ook `async` voor de arrowed function en `await` voor de regel waarin je de database aanroept.

Verder ziet de structuur van een database entry er binnen mijn applicatie als volgt uit:
```
  {
        "name": "",
        "age": "",
        "bio": "",
        "interests": ["", ""],
        "name_a": "",
        "age_a": "",
        "type_a": "",
        "breed_a": "",
        "bio_a": ""
  }
```

