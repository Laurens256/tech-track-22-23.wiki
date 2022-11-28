# Installatie
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)<br>

## Vereisten
1. 

## Stappen
Het downloaden en lokaal runnen van deze webapplicatie gaat als volgt:

### Clone deze repository
* Via de command line met ssh: `$ git clone git@github.com:Laurens256/tech-track-22-23.git`
* Via de command line met https: `$ git clone https://github.com/Laurens256/tech-track-22-23.git`
* Via de Github GUI: navigeer naar [de Github repo](https://github.com/Laurens256/tech-track-22-23). Klik de groene 'Clone' knop bovenaan de pagina.

### Spotify for Developers

### Environment variables
Na het clonen van de repository, kan je je eigen environment variables invullen. Sommige van deze variabelen zijn geheim en mogen dus niet naar je repo worden gepushed. Je voegt environment variables toe door een `.env` bestand aan te maken in de root van je projectfolder. In dat bestand voeg je de volgende regels toe:

* `CLIENT_ID=` de client id, ontvangen in de Spotify for developers dashboard.
* `CLIENT_SECRET=` de client secret, ontvangen in de Spotify for developers dashboard.
* `API_URI=` de url waar de gebruiker naartoe wordt gestuurd tijdens Spotify authorisatie.
* `REDIRECT_URI_DECODED=` de url waar de gebruiker naartoe wordt gestuurd na de oAuth authorisatie flow. Deze variabele is geen onderdeel van de Spotify authorization flow, maar onderdeel van mijn eigen projectstructuur.

De waardes van deze variabelen dienen direct na het `=` teken ingevuld te worden, zonder spatie ertussen. Iedere variabele staat op een aparte regel.

### Installeer de dependencies
Via de terminal, in de root van de projectfolder: `npm i`

### De development server starten
Via de terminal, in de root van de project folder: `npm run devstart`. Deze command start via Vercel een lokale server op port 3000.

Na deze stappen te volgen, kan je de webapplicatie vinden op `http://localhost:3000`.