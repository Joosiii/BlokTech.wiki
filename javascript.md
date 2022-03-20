# JavaScript Concepts
Door gebruik te maken van JavaScript kan je jouw applicatie of webpagina interactiever maken om daarmee het gebruiksgemak te verbeteren. Het gaat hier om zogenaamde 'Client-Side' Data die verwerkt wordt tot nieuwe mogelijkheden voor jouw als web-developer. Nu was ik door eerder gevolgde vakken al bekend met de ES5 versie van JavaScript, maar binnen het vak Front-End Developement was het tijd om gebruik te gaan maken van de nieuwere ES6 versie. Een paar nieuwe concepten binnen deze versie, welke ik in het ontwikkelen van de Front-End van mijn applicatie gebruikt heb, zal ik gaan uitleggen.

## New ways to define Variables
Binnen de ES5 versie was er één simpele manier om variabelen te definiëren, namelijk:
```
var variable = contents;
```

ES6 maakt het echter mogelijk om dit op twee nieuwe verschillende manieren te doen, namelijk:
```
const variable = contents;
&
let variable = contents;
```
Het verschil tussen de twee is dat `const` een vastgestelde variabele is, deze kan niet later in het script overschreven worden met een andere waarde. Met `let` kan dit echter wel, deze kan, net als dat dit met `var` kon, later nog overschreven worden en een andere waarde ontvangen. Het voordeel hiervan is dat je bij gebruik van const niet per ongeluk de waarde kan overschrijven wanneer dit niet de bedoeling is.

Voorbeelden van deze nieuwe manier van definiëren binnen mijn applicatie:
```
const divhuman = document.getElementById("humanprofile");
const divanimal = document.getElementById("animalprofile");
```
```
let interestarray = [];

Array.from(children).forEach(li => {
    interestarray.push(li.innerText);
});
```

## Arrowed Functions
Dan is er ook een nieuwe, iets kortere manier om functies te schrijven, namelijk 'Arrow Functions'. Met deze nieuwe functies hoef je je functies geen vaste naam meer te geven, en kan je bijvoorbeeld het `return` keyword weglaten. Ook kan je gemakkelijk parameters meegeven.

Zo zag een standaard ES5 functie eruit:
```
funtion FuntionName() {
    return contents;
}
```

Zo ziet de nieuwe Arrow Function eruit:
```
() => contents;
of bij wanneer er wat complexere code in staat
(x) => {
    const y = x*x;
}
```

Ook de Arrow Funcion heb ik gebruikt binnen mijn JavaScript code. Bijvoorbeeld in het volgende scenario:
```
interests.forEach((i) => {
    if (interestarray.includes(i) == true) {
    document.getElementById(i).checked = true;
    } else {
    document.getElementById(i).checked = false;
    }
});
```
Wanneer ik hier een normale functie had gebruikt, had ik de functie-naam tussen de brackets moeten zetten, en de functie op een aparte regel een naam moeten geven en moeten aanmaken. Dit is dus net iets efficiënter en duidelijker.