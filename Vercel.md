Vercel is een cloud Platform as a Service (PaaS). Op dit platform je kan gratis of tegen betaling, statische websites hosten. Toch is het mogelijk om hieraan een kleine backend te koppelen. Dit wordt gedaan wegens "serverless functions".

### Serverless functions
De naam serverless functions is eigenlijk een beetje misleidend. Deze functions worden namelijk wel gewoon op een server uitgevoerd. Het verschil met een "normale" structuur met server is dat de developer zelf geen server met bijvoorbeeld [Express](https://www.npmjs.com/package/express) op hoeft te zetten. Hierdoor kunnen developers zonder meteen een grote backend op te hoeven zetten, toch een aantal kleine functions op de backend uitvoeren. Dit is ideaal voor bijvoorbeeld applicaties waar maar één keer verbinding hoeft te worden gemaakt met een database. Hieronder volgt de structuur die een serverless function aanneemt.
```js
export default async function handler(req, res) {
	const data = ...
  	res.send({data: data});
}
```
Deze function wordt aangeroepen zodra de route met de bestandsnaam wordt aangeroepen. Als dit bestand bijvoorbeeld `fetchdata.js` heet, wordt deze function uitgevoerd wanneer er naar `www.voorbeelddomein.nl/fetchdata` genavigeerd wordt. Ook zou er data naar dit endpoint gePOST kunnen worden via `www.voorbeelddomein.nl/api/fetchdata`. Deze endpoint namen en een aantal andere behaviors kunnen worden aangepast in een `vercel.json` bestand.

<!-- ### Edge cloud computing
Een andere dienst die Vercel aanbiedt is cloud computing.  -->

### Bronnen
* [Vercel Wiki](https://en.wikipedia.org/wiki/Vercel)
* [Npm Express](https://www.npmjs.com/package/express)