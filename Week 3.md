Deze week zijn we begonnen met een uitleg over wanneer en waarom D3 te gebruiken. Dit was nog niet zo zeer gefocussed op hoe D3 werkt, maar meer op in welke situatie je D3 zou kunnen gebruiken ten opzichte van bijvoorbeeld een simpeler alternatief als Chart.js. Meer over deze analyse is te lezen bij [D3](https://github.com/Laurens256/tech-track-22-23/wiki/d3).

### Oefeningen
De oefeningen van deze week gingen over het begrijpen en gebruiken van D3 en het maken van api/Ajax calls. 

Het gebruik van D3 is nog best ingewikkeld en is iets wat ik eigenlijk aan het uistellen tot het einde van het project. Daarom is het goed dat ik door middel van deze oefeningen toch al wat kennis op doe over D3. Meer over mijn bevindingen van D3 zijn [hier](https://github.com/laurens256/tech-track-22-23/wiki/d3) te lezen.

### College
Deze week kregen we een gastcollege van Wimer Hazenberg. Hij is werkzaam bij Clarify als director interactive, Clarify is een bedrijf wat complexe zaken "clarified" door middel van (data)visualisaties. Meer over zijn interessante gastcollege is te lezen bij [Gastcollege Wimer Hazenber](https://github.com/Laurens256/tech-track-22-23/wiki/gastcollege-wimer-hazenberg).

### Mijn visualisatie
Deze week heb ik veel code voor mijn eigen visualisatie opgeschoond en verbeterd. Zo ben ik begonnen aan het implementeren aan Typescript interfaces en heb ik de [HTTP_interceptor](https://angular.io/api/common/http/HttpInterceptor) geimplementeerd. Dit zorgt ervoor dat ik in de toekomst veel minder code hoef te schrijven en dat ik veel vrijer ben in het maken van Http requests. Hieronder een deel van de code voor de HTTP_interceptor.
```ts
  public intercept(req: HttpRequest<HttpEvent<Request>>, next: HttpHandler): Observable<HttpEvent<Response>> {
    const modifiedReq: HttpRequest<HttpEvent<Request>> = req.clone({ setHeaders: this.tokenService.getAuthHeader });
    return next.handle(modifiedReq);
  }
```

### Bereikt
Deze week heb ik veel geleerd over D3 en Http requests. Hoewel ik D3 zelf (nog) niet toepas in mijn project, is het wel handig om hier al over te leren en om een goede bron te hebben voor informatie hierover.
Mijn eigen code heb ik een stuk opgeschoont en ik heb wat modules / functions toegepast om mijn code efficiënter te maken.