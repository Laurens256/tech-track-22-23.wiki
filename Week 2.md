Deze week zijn we bezig geweest met het opzetten van de basis van ons project. Hiervoor hebben wij een boilerplate aangeleverd gekregen. Omdat ik zelf al een klein beetje begonnen was en gebruik maak van een Typescript framework, was de boilerplate niet nodig voor mij. Verder zijn we deze les veel zelfstandig bezig geweest met het zoeken van databronnen of al met een begin maken aan het project. Ik ben zelf bezig geweest met onderzoeken naar de tools en structuur voor mijn code. Hier is meer over te lezen bij mijn research over [Vercel](https://github.com/Laurens256/tech-track-22-23/wiki/vercel).

### Oefeningen
De thuiswerkopdrachten voor deze week waren om onderzoek te doen naar api's / databronnen voor het project. Ik had zelf al wat meer onderzoek gedaan naar de Spotify api maar besloot toch nog wat onderzoek te doen naar andere api's die me leuk leken. Mijn onderzoek over databronnen / api's is [hier](https://github.com/Laurens256/tech-track-22-23/wiki/mogelijke-onderwerpen) te lezen.

### College
Woensdag kregen we een gastcollege van [Cas Obdam](https://nl.linkedin.com/in/cas-obdam-72480169). Cas is een oud- HvA student en is nu data engineer bij [DEPT](https://www.deptagency.com/nl-nl/), een "full-service digital agency". Hij heeft ons onder andere verteld over de workflow, tools en klanten van DEPT. Meer over zijn college is te lezen bij [Gastcollege Cas Obdam](https://github.com/Laurens256/tech-track-22-23/wiki/gastcollege-cas-obdam).

### Mijn visualisatie
Deze week heb ik besloten om voor mijn backend Vercel te gebruiken in plaats van Express. Hier heb ik voor gekozen omdat ik relatief weinig backend code heb en Vercel zich hier erg goed tot leent. Verder heb ik een start gemaakt aan een structuur voor mijn frontend. Dit blijkt nog best veel werk maar ik maak het waarschijnlijk ook een beetje moeilijk voor mezelf door teveel te willen:). Hieronder het grootste deel van de Vercel backend:
```js
export default async function handler(req, res) {
  const tokensRaw = (await fetch('https://accounts.spotify.com/api/token', {
    method: 'POST',
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code: req.query.code,
      redirect_uri: api_uri,
    }).toString(),
    headers: {
      'Authorization': 'Basic ' + Buffer.from(`${client_id}:${client_secret}`).toString('base64'),
      'Content-Type': 'application/x-www-form-urlencoded',
    }
  })).json();
  res.redirect(301, `${redirect_uri}?access_token=${tokens.access_token}`)
}
```

### Bereikt
Deze week heb ik beter onderzoek gedaan naar mogelijke onderwerpen / databronnen voor mijn visualisatie. Uit dit onderzoek is de Spotify api voortgekomen als favoriet.
Verder heb ik de structuur van mijn project een beetje omgegooid. Ik ben van Express servers overgestapt naar Vercel serverless.