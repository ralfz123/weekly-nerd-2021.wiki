###### Ralf | 31 mei 2021
# Clientside vs Serverside rendering on the frontend (JS)
ClientSide en ServerSide rendering. Welke is nou beter? Of is er geen beter? Of hebben ze alle twee een totaal ander doel? Ik zal in dit artikel mijn eigen mening over de verschillen en voor- en nadelen vertellen .


## Eerste aanraking
Dit jaar startte ik voor het eerst met het verkennen van SS (ServerSide) rendering. Nee, ik maak een grapje, dit is de tweede keer dat ik met SS rendering werk. Node.js is the server waar ik mee heb gewerkt. Het is een heldere omgeving waar je een SS rendered app van kan maken. Echter snapte ik niet helemaal wat SS was en wat dan ook het verschil was tussen SS en CS (ClientSide) rendering. 

Ik stelde mijzelf dan ook vaak de vraag wanneer er dan CS rendering nodig was. En òf er wel CS rendering nodig was. Want ja, ik had toch een SS rendered app, dus waarom zou ik dan nog CS JavaScript toevoegen? Ik zal proberen in dit artikel mijn visie uit te leggen hierover.

## Usecase
Het meest simpele en logische uitleg wat ik jou kan geven is: **_het hangt af van je use-case_**. Je kan namelijk de user een wit scherm willen geven voordat de app geladen is of je geeft de user een scherm dat al is geladen, waar na een paar tellen de data erin wordt gerenderd. Hieronder zal ik wat voor- en nadelen uitleggen die jou hopelijk een duidelijker beeld geven wat de verschillen zijn.

## De Voor- en Nadelen
### ServerSide
✅  Levert bij initial pageload een pagina, met data dat paar tellen later wordt gerenderd.

✅  Zorgt ervoor dat de user zijn/haar computer niet wordt aangetast tijdens het fetchen van API data, omdat dit op de server wordt gedaan.

✅  Je kunt veel makkelijker data bijhouden. ( Zie [Server | Data Management](#https://github.com/ralfz123/weekly-nerd-2021/wiki/Article-1#server--data-management))   

❌  Je hebt kennis nodig van hoe servers werken.

❌  Je moet connectie hebben met de Front-end.

❌  Voor database purposes moet je een database connectie hebben en .env files hebben, wat een hoop tijd kan kosten.

### ClientSide
✅  Hoge performance: het is snel omdat het statische html pagina's zijn en het niet zal refreshen of re-renderen. Dit bespaart een hoop power en RAM.

✅ Herbruikbare componenten die je door elkaar heen kan gebruiken op alle pagina's zonder een request naar de server elke keer te moeten doen. Dit zorgt voor gebruiksvriendelijkheid en goede performance per pagina.

✅ Snelheid. Het genereert de HTML die weergegeven moet worden. Dit betekent dat de DOM alleen voldoende code bevat die naar verwachting wordt weergegeven door de HTML inhoud. Hoewel de DOM meer code moet verwerken, kost het niet veel tijd om het te renderen. Door [_lazy loading_](https://betterprogramming.pub/learn-lazy-loading-through-a-simple-example-b2c318aa0624) wordt het CS renderen veel sneller dan SS renderen.


❌  De SEO pakt niet goed uit bij CS rendering, omdat het tijd kost om de data te renderen vanaf de JS bestanden naar de HTML. Hierdoor heeft dit een negatief effect op de SEO.

❌  Het laadt aan het begin eerst de hele JavaScript in. Daarbij zitten API calls voor data om de HTML elemeten te vullen met data via DOM manipulatie. Hierdoor duurt het laden aan het begin erg lang, langer dan SS rendering. Ook geeft de site dan aan het begin eerst een lege witte pagina.

❌  Het cachen van de html gaat wat moeilijker, omdat de html bij het laden aan het begin nog niet aanwezig is. Daardoor kunnen de browsers de structuur van de HTML niet cachen.  

## Sterke kant | ServerSide

De server heeft wat mooie opties, zoals:
- Je kan op de server fetches uitbrengen naar een data API. Dit gaat 'ten koste' van het werkgeheugen van de server, niet van het werkgeheugen van de client. Ook kan je op de server deze data bewerken (filteren) voordat je ermee aan de slag gaat.  Denk hierbij aan het gebruik maken van de [Higher Order Functions](https://www.codecademy.com/learn/game-dev-learn-javascript-higher-order-functions-and-iterators/modules/game-dev-learn-javascript-iterators/cheatsheet) [_map_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map?retiredLocale=nl), [_filter_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter?retiredLocale=nl) en [_reduce_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce).
- Je kan een connectie met een database hebben
- Je kan de user meer met rust laten, zodat hij/zij alleen hoeft te wachten hij/zij iets opvraagt, dan pas iets doen en dat iets teruggeven.

De server die ik nu vaak gebruik en waar ik ook goede ervaring, nu al, mee heb is [NodeJS](https://nodejs.org/en/about/) server. In principe is dit een backend functionaliteit, omdat het werkt met requests en responses. Bovendien zijn de resources over plain JS en een server waar meestal dan wel 9 van 10 keer gebruik wordt gemaakt van de NodeJS server. Bij de NodeJS server, maak ik ook vaak gebruik van het Express server framework. Dit is een mooie implementatie waardoor je je app beter kan structureren en je server werkt overzichtelijker met de `app.use(cors())` afkortingen bijvoorbeeld.

<img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Node.js_logo_2015.svg" width=250px  />

[Bron](https://commons.wikimedia.org/wiki/File:Node.js_logo_2015.svg)

#### Werking server
Hieronder is een goede illustratie die de werking tussen NodeJS, Express, browser, user en de database goed uitlegt:
<img src="https://i.stack.imgur.com/7o8ED.png" width=600px />

[Bron](https://stackoverflow.com/questions/29446462/nodejs-how-to-update-client-after-external-program-has-returned)
### Templating Engine

Wat aan het nodejs schema afbeelding hier erg mooi aan is, is dat je ook een templating kan gebruiken om de data te renderen in een template. Templating is niets meer dan het renderen van data in een template (html file) waardoor je dus de 'html elements' dynamisch maakt. Zo kun je bijvoorbeeld data van een voetbalwedstrijd in een template renderen. Deze data kan steeds worden geupdate in de API, en daardoor update hij ook automatisch in je template. Ook kan je de views, hoe dus de templates worden genoemd, opslitsen in delen. Dus de head en footer kan je eruit halen en los in een aparte file zetten. Dan laad je deze file in in je pagine template en hierdoor heb je dus een dynamische app waardoor je niet sommige code opnieuw hoeft te schrijven. Dit werkt heel erg mee aan het DRY principe (_**D**on't **R**epeat **Y**ourself_).
De templating engine die ik vaak gebruik is [`.ejs`](https://ejs.co/), omdat ik vind dat ejs een fijne manier van werken heeft. Er zijn ook andere templating engines zoals pug en mustache. Iedere templating engine heeft weer zijn eigen manier van werken, maar uiteindelijk komt het allemaal op hetzelfde neer.

Hieronder is een voorbeeld van templating uit een project van mij ( [_Link project_](https://github.com/ralfz123/CATCH-YOUR-LAUGH--PWA) ) waarbij ik een array die op de server staat render in deze template. Het is vrij eenvoudig om dit toe te passen en het werkt, als je het mij vraagt, erg logisch en zoals verwacht.

```js
<ol>
    <% if(favouritesArray.length > 0){ %> <%
    favouritesArray.forEach(({cat, setup, punchline, id}) => { %>
    <li>
    <img src="<%= cat %>" alt="" />
    <div>
        <p><%= setup %></p>
        <p><%= punchline %></p>
    </div>
    <div>
        <a href="/favourites/<%- id %>" class="checkBtn"></a>
        <form action="/favourites" method="POST">
        <input type="hidden" value="<%- cat%>" name="cat" />
        <input type="hidden" value="<%- setup%>" name="setup" />
        <input type="hidden" value="<%- punchline%>" name="punchline" />
        <input type="hidden" value="<%- id%>" name="id" />
        <button class="deleteBtn" type="submit"></button>
        </form>
    </div>
    </li>
    <% }) %> <% }else{ %>
    <p>No favourite combo's yet 🙁</p>
    <% }%>
</ol>
```


[Bron code](https://github.com/ralfz123/CATCH-YOUR-LAUGH--PWA/blob/master/views/pages/favourites.ejs#L18-L42)

## Sterke kant | ClientSide
### Sockets

Aan de andere kant, op het moment dat je gebruik wilt maken van bijvoorbeeld sockets, kun je dit eigenlijk niet realiseren met templating engines (SS rendering). Omdat je bij sockets (realtime) gebruik maakt van events die tussen client en server heen en weer springen, en je ze vervolgens weer bij de client opvangt, maak je hier gebruik van cs rendering. Eerst selecteer je een element in de DOM en dan vul je dat element met de data die je uit het event van de server hebt ontvangen. Dit ziet er dan als volgt uit:

Uit een project ( [_link project_](https://github.com/ralfz123/real-time-web-2021) )

```js
export function outputLikedRecipe({ preview }) {
  const recipesContainer = document.querySelector('.likedRecipes');
  const recipesList = document.querySelector('.likedRecipes ul');
  recipesContainer.setAttribute('style', 'animation:glow .5s ease-in-out');

  // Removes HTML msg container after 1.5 s
  setTimeout(function () {
    recipesContainer.setAttribute('style', '');
  }, 1200);

  const li = document.createElement('li');
  let recipeImage = document.createElement('img');

  recipeImage.setAttribute('src', preview);

  li.appendChild(recipeImage);
  recipesList.appendChild(li);
}
```
 
[Bron code](https://github.com/ralfz123/real-time-web-2021/blob/main/public/js/render.js#L59-L76)

## De perfecte combinatie
Persoonlijk vind ik de combinatie Node.js en Progressive Web App de perfecte combinatie. Waarom? Omdatje er eigenlijka alles in hebt. Service worker, manifest.json en natuurlijk de server. Vanuit de server kan je data van een API halen en die renderen in de bijvoorbeeld `.ejs` of `.pug` template. Hiervoor heb je dus geen clientside JavaScript voor nodig. Wèl kan je de applicatie Realtime maken waardoor je sockets nodig hebt. Een handige tool waarmee ik gewerkt hebis [socket.io](https://socket.io/). Hiermee kun je bepaalde events zowel vanuit server naar client als andersom sturen. Hier heb je dus CS rendering in plaats van SS rendering. Voor sockets is dit dus de makkelijke optie.

### Is CS rendering dan nog nodig?
Ja, je hebt CS JavaScript nodig op het moment dat je een realtime applicatie wilt maken. Dan gebruik je in plaats van POST request emit events die heen en weer schieten tussen client en server. Natuurlijk kan je cs js ook nodig hebben als je iets extra's wil toevoegen aan je app. Denk hierbij aan een loader state bijvoorbeeld. Dat heb ik namelijk gedaan met client side javascript.

## Server | Data Management
Op de server kun je data bijhouden. Er zijn een aantal manieren hoe je dit kunt aanpakken. Hieronder leg ik de 3 meest gebruikte methodes uit:

### JSON bestand / Array / Object
Op de server kan je een json bestand en een array of object bewaren. Dit heet dan een _globale_ variabele (array of object). Waarom zou je dit doen? Dit zou je kunnen doen, omdat je bijvoorbeeld iets kleins moet onthouden, zoals een `id` van een room of gebruiker. Of de liked items van een gebruiker. Dit is een vrij simpele manier van data management. Echter is dit alleen mooi wanneer je dus weinig data wilt bijhouden. Als dit meer dan hierboven genoemd wordt, zal je kunnen kijken naar cookies of een database.

### Cookies
Een HTTP-cookie, oftewel cookie, is een klein stukje data dat een server naar de webbrowser van de user stuurt. De browser kan het opslaan en terugsturen met latere verzoeken naar diezelfde server. Meestal wordt het gebruikt om te zien of twee verzoeken afkomstig zijn van dezelfde browser, bijvoorbeeld door een gebruiker ingelogd te houden (sessions). Het onthoudt _stateful_ informatie voor het _stateless_ HTTP-protocol. Je kunt bij cookies denken aan sessions die dus bijvoorbeeld de login waardes of highscores bijhouden. Hiervoor is een cookie erg gemakkelijk, en omdat het ook zo weinig (mogelijk) data bevat, gaat dit niet ten koste van de gebruiker zijn/haar GPU. Maar wanneer het om echt veel data gaat, zou je gebruik kunnen maken van een database. Maar ook hier hangt het echt weer af van je use case. Als je bijvoorbeeld highscores wilt bijhouden van een applicatitie in een soort leaderboard, dan wil je dat die scores dus altijd blijven staan. In dat geval zul je gebruik kunnen maken van een database. Maar als dit niet het geval is en je het gewoon tijdelijk wil behouden, dan kun je aan array/object of cookies denken.

<img src="https://media2.giphy.com/media/xT0xeMA62E1XIlup68/giphy.gif?cid=ecf05e4773u6331t3us60hqj1iqcf0q2v2dwk3aacrznvfma&rid=giphy.gif&ct=g" width=500px />

[Bron](https://giphy.com/gifs/sesamestreet-xT0xeMA62E1XIlup68)

### Database
Een database is een verzameling informatie die zo is georganiseerd dat deze gemakkelijk toegankelijk, beheerd en bijgewerkt kan worden. Zo is het voor een frontend developer ook zeer cruciaal dat hij/zij in de database kan en de data kan bekijken, aanpassen en/of manipuleren. Bovendien zijn de voordelen onder andere dat je in een database data kan opslaan, die voor iedere user ,die daar toestemming voor heeft, te zien is in de app. Deze data blijft staan en zal nooit vergaan, tenzij de beheerder van de database kiest om de data te verwijderen. Echter vind ik het wel een voorwaarde dat de database alleen gebruikt mag worden als er veel data is en een complexe datastructuur heeft. Ook hier hangt het weer af per use case, maar over het algemeen is een database alleen nodig als er veel data te beheren valt.
Ook is het voordeel van een database dat je de data kan updaten door de overzichtelijke methodes die geïmplementeerd zitten in de database. Methodes zoals `findById()`, `updateOne()` of `deleteOne()` zijn super handig op het moment dat je de data wilt aanpassen of krijgen uit de database. Zo is het wel handig dat de database hier goede documentatie over heeft, zodat jij als frontend developer direct begrijpt hoe deze methodes te gebruiken zijn.

Daarom vind ik het van zelfspreke dat je kiest voor een database die goede documentatie heeft en waar veel mensen al ervaring mee hebben. Dit, omdat als je onbekende databases gebruikt waarvan karige docuemntatei is en waar wein mensen ervarign mee hebben, je bij bugs bijvorbeeld niet echt snel door kan gaan. Zo vind ik ook dat je als frontend developer op zoek moet gaan naar de juiste database voor jouw applicatie. Hier moet je dus kijken naar en testen met verschillende databases.
Zo heb ik vaak genoeg gekozen voor de [MongoDB](https://www.mongodb.com/) database. Waarom? Omdat er super veel en goede documentatie over te vinden is en veel mensen het gebruiken. Zo zijn er al een aantal versies gemaakt waarbij alle kinderziektes aan het begin eruit zijn verwerkt. Ook maakt MongoDB gebruik van overzichtelijke [methodes](https://docs.mongodb.com/manual/reference/method/#collection) die je als developer zeer hard nodig hebt. Zelf gebruik sinds een halfjaar [mongoose](https://mongoosejs.com/). Dit is het modellenstructuur van mongoDB, waarbij je de structuur van de data van te voren al kan aangeven. Ik vind dit erg handig om te gebruiken en zo zullen er minder snel problemen komen met de verschillende types van de data keys. Mongoose heeft zelf ook een erg sterke [documentatie](https://mongoosejs.com/docs/guide.html) waar ik vaak genoeg op kijk. In de toekomst ben ik nog niet van plan om over te stappen op een andere database, ook omdat mongodb een erg overzichtelijke UI heeft op het dashboard van de data.

<img src="img/weeklymingle-1/article/mongodb.png" width=900px />

## Mening
- Wat vind ik hiervan - data op server
- Geen fieten opnomene als artikel, dats saai
- Hoe denk ik er mee gaan te leven? Zou het in toekomst zo worden gebruikt of anders?


## Conclusie
Het hangt dus echt af van/voor welke use case je de applicatie wilt gebruiken en welke user scenario's en key features erin moeten zitten. Ook als je het mij zou moeten vragen is er _geen_ goed of slecht. Wèl heb ik een mening over wat netter is; dan gaat mijn mening sterk uit naar SS rendering, omdat je daar niet specifieke DOM elementen moet selecteren. Nee, het rendert gewoon de data in de template en that's it. Verder is het aan jou als developer de vrijheid om te kiezen en daar goed over na te denken. Je project van te voren al technisch uitdenken helpt erg goed, zeg ik uit ervaring. De methode MoSCoW helpt dan daarbij erg om te kijken wat prioriteit heeft. Bovendien kan je ook een extra lijstje erbij maken om een tijdindicatie per taak te geven. Echter moet dit je echt liggen, want het kan ook zoals bij mij, dat wanneer je de tijd-deadline niet haalt, je dan nog meer gaat stressen. Kies verstandig. 😉 

Bovendien kan je als je dus kiest voor SS rendering en het bijhouden van data (dit kan ook CS rendering, maar ik noem dit omdat we het over rendering hebben en bij SS rendering heb je data die je gelijk in de template kan renderen.), kan je kiezen uit een paar opties: database, array/object/jSON file op de server of cookies. Ook dit hangt weer van je use case af. Wil je gebruik maken van data die je later ook weer een keer wilt gebruiken, dan zou ik je de database aanraden. Hier kan je alle data in opslaan en makkelijk terugvinden door de methodes die de database voorziet. Voor de array/object/json bestand op de server of cookies is het tijdelijk. Bij het opnieuw runnen van de server worden deze omgevingen leeggehaald. Je kunt dan de data die je erin had gestopt niet meer gebruiken, omdat ze niet meer aanwezig zijn. Echter kan je natuurlijk ook met een CS rendered app data bijhouden op de server en de user met rust laten voor data management. En daar kan je altijd dan nog bepalen of je CS rendering nodig hebt of dat je het gewoon over laat aan de templating engine die data van de server erin rendert.


^ - mening over datamanagment concluderen nav geschreven tekst.
- Advies
- Gebruik voor hele kleine apps gewoon CS render edapp. Voor wat grotere en als je iets wil bijhouden op de server een nodejs server. Daar kan je altijd dan nog bepalen of je CS render nodig hebt of dat je het gewoon over laat aan de templating render vanuit de server.
