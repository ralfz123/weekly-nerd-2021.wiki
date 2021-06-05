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

## Wat is de perfecte combinatie
Persoonlijk vind ik de combinatie Node.js en Progressive Web App de perfecte combinatie. Waarom? Omdatje er eigenlijka alles in hebt. Service worker, manifest.json en natuurlijk de server. Vanuit de server kan je data van een API halen en die renderen in de bijvoorbeeld `.ejs` of `.pug` template. Hiervoor heb je dus geen clientside JavaScript voor nodig. Wèl kan je de applicatie Realtime maken waardoor je sockets nodig hebt. Een handige tool waarmee ik gewerkt hebis [socket.io](). Hiermee kun je bepaalde events zowel vanuit server naar client als andersom sturen. Hier heb je dus CS rendering ipv SS rendering. Voor sockets is dit dus de makkelijke optie.

## Heb je clientside rendering nodig nog
Ja, je hebt cs js nodig op het moment dat je een realtime applicatie wilt maken. Dan gebruik je ipv POST request emit events die heen en weer schieten tussen client en server. Natuurlijk kan je cs js ook nodig hebben als je iets extra's wil toevoegen aan je app. Denk hierbij aan een loader bijvoorbeeld. Dat heb ik gedaan met client side javascript.


## Server features, wat je niet hebt bij een cs rendered app
<img src="https://www.true.nl/wp-content/uploads/2015/05/Node-js.png" width=200px />

meer mogelijkheden
- api data fetch
- connectie db
- de user meer met rust laten, wachten tot user ietsopvraagt, dan pas iets doen en dat iets teruggeven

- Nodejs (SS) is backend, or also frontend. Serverside = backendd (req,res) and data bewerkng  || vanilla JS from user input or what client sees  = CS rendering.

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
