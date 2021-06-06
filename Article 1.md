###### Ralf | 31 mei 2021
# Clientside vs Serverside rendering on the frontend (JS)
Dit is een overeenkmst maar ook verschil tussen cs en ss erendering, but what is better? Or is there eigenlijk een better? Of zijn het two different things with each another approach? Ik zal in dit artikel mijn eigen mening over de verschillen en voordelen nadelen vertellen hierover.

## `Inital touch`
Dit jaar startte ik met het verkennen van SS (ServerSide) rendering. Nee, ik maak een grapje, dit is de tweede keer dat ik met SS rendering werk. Node.js is the server waar ik mee heb gewerkt. Het is een heldere omgeving waar je een SS rendered app van kan maken. Echter snapte ik niet helemaal wat SS was en wat dan ook het verschil was tussen SS en CS (ClientSide) rendering. 

Ik stelde mijzelf dan ook vaak de vraag wanneer er dan CS rendering nodig was. En òf er wel CS rendering nodig was. Want ja, ik had toch een SS rendered app, dus waarom zou ik dan nog CS JavaScript toevoegen? Ik zal proberen in dit artikel mijn visie uit te leggen hierover
## Usecase
Het meest simpele en logische uitleg wat ik jou kan geven is: het hangt af van je use-case. Je kan namelijk de user een wit scherm willen geven voordat de app geladen is of je geeft de user een scherm dat al is geladen, maar waarna na een paar tellen de data erin wordt gerenderd.

## Voordelen nadelen
### ServerSide

✅
- Levert bij initial pageload een pagina, met data dat paar tellen later wordt gerenderd
- Zorgt ervoor dat de user zijn/haar computer niet wordt aangetast tijdens het fetchen van API data, omdat dit op de server wordt gedaan.
- Je kunt veel makkelijker data bijhouden. ( [link anchor]())


❌
- Je hebt kennis nodig van hoe servers werken
- Je moet connectie hebben met de Front-end
- Voor database purposes moet j een database connectie hebben en .env files hebben


### ClientSide
❌
 - Geeft lege witte pagina bij initial pageload

## Waar is SS en CS sterk in

- CODE RTW SOCKETS CS LATEN ZIEN
|| vanilla JS from user input or what client sees  = CS rendering--> rtw sockets

- CODE PWA LATEN ZIEN TEMPLATING

## Wat is de perfecte combinatie
Persoonlijk vind ik de combinatie Node.js en Progressive Web App de perfecte combinatie. Waarom? Omdatje er eigenlijka alles in hebt. Service worker, manifest.json en natuurlijk de server. Vanuit de server kan je data van een API halen en die renderen in de bijvoorbeeld `.ejs` of `.pug` template. Hiervoor heb je dus geen clientside JavaScript voor nodig. Wèl kan je de applicatie Realtime maken waardoor je sockets nodig hebt. Een handige tool waarmee ik gewerkt hebis [socket.io](). Hiermee kun je bepaalde events zowel vanuit server naar client als andersom sturen. Hier heb je dus CS rendering ipv SS rendering. Voor sockets is dit dus de makkelijke optie.

## Heb je clientside rendering nodig nog
Ja, je hebt cs js nodig op het moment dat je een realtime applicatie wilt maken. Dan gebruik je ipv POST request emit events die heen en weer schieten tussen client en server. Natuurlijk kan je cs js ook nodig hebben als je iets extra's wil toevoegen aan je app. Denk hierbij aan een loader state bijvoorbeeld. Dat heb ik namelijk gedaan met client side javascript.


## Server features, wat je niet hebt bij een cs rendered app
<img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Node.js_logo_2015.svg" width=200px />

[Bron](https://commons.wikimedia.org/wiki/File:Node.js_logo_2015.svg)

Meer mogelijkheden
- Je kan op de server fetches uitbrengen naar een data API. Dit gaat 'ten koste' van het werkgeheugen van de server, niet van het werkgeheugen van de client. Ook kan je op de server deze data bewerken (filteren) voordat je ermee aan de slag gaat.  Denk hierbij aan het gebruik maken van de Higher Order Functions _map_, _filter_ en _reduce_.
- Je kan een connectie met een db hebben
- Je kan de user meer met rust laten, zodat hij/zij alleen hoeft te wachten hij/zij iets opvraagt, dan pas iets doen en dat iets teruggeven.

De server die ik nu vaak gebruik en waar ik ook geode ervaring, nu al, mee heb is NodeJS server. In principe is dit een backend functionaliteit, omdat het werkt met requests en responses. Bovendien zijn de resources over wanneer je vragen hebt met plain JS en een server, dan wordt er 9 van 10 keer gebruik gemaakt van de NodeJS server. Bij de NodeJS server, maak ik ook vaak gebruik van het Express server framework. Dit is een mooie implementatie waardoor je je app beter en goed kan structureren.


Hieronder is een afbeelding die deze werking heel mooi uitlegt:
<img src="https://i.stack.imgur.com/7o8ED.png" width=500px />

[Bron](https://stackoverflow.com/questions/29446462/nodejs-how-to-update-client-after-external-program-has-returned)

Wat hier erg mooi aan is, is dat je ook een templating kan gebruiken om de data te renderen in een template. Templating is niets meer dan het renderen van data in een template (html file) waardoor je dus de 'html elements' dynamisch maakt. Zo kun je bijvoorbeeld data van een voetbalwedstrijd in een template renderen. Deze data kan steeds worden geupdate in de API, en daardoor update hij ook automatisch in je template. Ook kan je de views, hoe dus de templates worden genoemd, opslitsen in delen. Dus de head en footer kan je eruit halen en los in een aparte file zetten. Dan laad je deze file in in je pagine template en hierdoor heb je dus een dynamische app waardoor je niet sommige code opnieuw hoeft te schrijven. Dit werkt heel erg mee aan het DRY principe (_**D**on't **R**epeat **Y**ourself_).
De templating engine die ik vaak gebruik is [`.ejs`](https://ejs.co/), omdat ik vind dat ejs een fijne manier van werken heeft. Er zijn ook andere templating engines zoals pug en mustache. Iedere templating engine heeft weer zijn eigen manier van werken, maar uiteindelijk komt het allemaal op hetzelfde neer.

Hieronder is een voorbeeld van templating uit een project van mij ([link](https://github.com/ralfz123/CATCH-YOUR-LAUGH--PWA)) waarbij ik een array die op de server staat render in deze template.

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


[Bron])https://github.com/ralfz123/CATCH-YOUR-LAUGH--PWA/blob/master/views/pages/favourites.ejs#L18-L42

- Wat vind ik hiervan
- Geen fieten opnomene als artikel, dats saai
- Hoe denk ik er mee gaan te leven? Zou het in toekomst zo worden gebruikt of anders?

Server data management
Er zijn 3 keuzes:
- Server --> json File of array/Obj
- Database
- Cookies

## Conclusie
Gebruik voor hele kleine apps gewoon cs render edapp. Voor wat grotere en als je iets wil bijhouden op de server een nodejs server. Daar kan je altijd dan nog bepalen of je cs render nodig hebt of dat je het gewoon over laat aan de templating render vanuit de server.








<!-- # Datamanagement state: on the server vs database
What is the purpose by a FD and it differs per use case. -->

<!-- ------- 
# Semantische HTML
Semantiek is het principe dat mij vanaf jaar 1 aan de opleiding CMD interesse doet wekken. Ik ben een persoon die van overzicht houd en zich bij werk graag aan de regels/criteria houdt. Daarom vind ik het interessant om het te hebben over semantiek bij HTML.

1.0 Why Semantic HTML?
Michel Abdad edited this page on 30 Jun 2020 · 3 revisions
image

Semantic literally means the ‘meaning’ of words or certain symbols. Usually you can only understand something when you know the meaning of it, for example when fully reading a sentence you may understand it because you know the meaning of all the words in the sentence.

Semantic HTML is not some sort of new version of HTML. It emphasizes on the name of an element matching the content of the same element. This results in HTML tags that have meaningful names relative to their content, if a stranger could read the names of your elements and understand what content they could have it means you’re implementing semantic HTML the right way.

Some examples of semantic HTML tags:

<article>
<aside>
<nav>
<main>
<section>
Some examples of non-semantic HTML tags:

<div>
<span>
As you may have noticed, the examples of semantic HTML elements clearly state the meaning of their tag, something that a

doesn’t do. This doesn’t mean you’re not allowed to use
tags, they can be useful in some cases and are very regularly used on the web. It does mean that it’s not best practice to be using
tags everywhere when there are semantic tags that you could be using instead.
But Why? 🤔
There’s a lot of reasons why it’s handy to apply semantic HTML within your application, it’s true that in most cases you don’t need them for your application to function normally, but that doesn’t mean that they won’t make your life just a little easier.

Some of these reasons include:

Faster loading time: when the client only has to load HTML tags instead of a bunch of
tags along with unnecessary class attributes it results in a faster loading time.
Better accessibility: screenreaders and alternative browsers function a lot better when semantic HTML is applied, cause you they know the ‘meaning’ of tags.
Better responsive design: much easier to apply responsive design for semantic HTML.
Neater CSS: CSS is more organized when not having to define classes everywhere.
Obviously neater HTML!!: the same goes for your HTML being more organized when there’s a clear difference and meaning to tags.
-->
