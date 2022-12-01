Deze week zijn we vooral bezig geweest met onze visualisatie en hebben we veel momenten gehad om vragen stellen. 

### Feedback
Deze week was veel gericht op vragen en antwoorden. Voor mij was dit project tot dusver best soepel gegaan. Deze week ervaarde ik echter wat problemen met het positioneren van mijn svg's. De structuur die ik eerst gebruikte was als volgt:
```html
<div>
	<svg></svg>
	<svg></svg>
	<svg></svg>
</div>
```
Het probleem met deze structuur is dat alle svg's ten opzichte van de `div` container worden gepositioneerd. Wat ik wil is dat alle svg's ten opzichte van 1 hoofd- svg worden gepositioneerd. Daarvoor heb ik met de feedback van Robert de volgende structuur bedacht.
```html
<svg>
	<svg></svg>
	<svg></svg>
</svg>
```
Op deze manier worden alle child svg's gepositioneerd ten opzichte van de parent svg. Waar nodig kan ook nog een toegevoegd `<g>` worden om svg's te groeperen.

### Mijn visualisatie
Deze week heb ik besloten (vooralsnog) geen D3 te gebruiken voor mijn visualisatie. In plaats daarvan, gebruik ik gewoon Javascript om svg elementen toe te voegen aan een container.
<p align="center">
	<img src="./img/week5.png" alt="tussentijdse schermafbeelding van visualisatie">
</p>

Verder is het gelukt om mijn project via Vercel online te zetten. Dit ging gelukkig makkelijker dan ik had verwacht. De visualisatie is online te bekijken via: [tech-track-22-23.app.vercel](https://tech-track-22-23.app.vercel). Om in te kunnen loggen, moet de admin (ik) het Spotify account toevoegen via de developer dashboard. Dit is een restrictie van de development mode waarin mijn project zich bevindt.

### Bereikt
Deze week heb ik vooral visueel veel vooruitgang gemaakt in mijn visualisatie. In principe staat alle code om mijn visualisatie helemaal af te maken. Ik hoef alleen nog wat van mijn visuals af te maken en de code om deze te implementeren copy-pasten.