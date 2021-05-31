###### Ralf | 31 mei 2021

<img src=https://media0.giphy.com/media/llKJGxQ1ESmac/giphy.gif width=400px />

[Bron](https://giphy.com/gifs/computer-nerd-typing-llKJGxQ1ESmac)

# Hoe deploy je een applicatie via de Heroku CLI?
Sinds een halfjaar gebruik ik Heroku voor het deployen van mijn applicaties. Het is een onwijs fijne tool en het werkt super gemakkelijk. Ook was mijn eerste aanraking met de terminal vorig jaar mei tijdens Project Tech. Dit was echt super nieuw voor mij en ik raakte helemaal in de war met allerlei commands dat ik ze op moest schrijven op een lijstje om ze zo niet te vergeten. Veel mensen om mij heen deployen ook hun applicaties op sites als [Heroku](www.heroku.com), [Netlify](https://www.netlify.com/), [Vercel](https://vercel.com/) en [Glitch](https://glitch.com/). Uit mijn test vind ik Heroku het fijnste werken. En dan vraag je je af: waarom dan? Ik vind het fijn werken omdat de Heroku CLI zo krachtig is. Men gebruikt over het algemeen vaak de site/dashboard van Heroku zelf. Daar is helemaal niks mis mee, begrijp me niet verkeerd. Maar omdat ik mij aan het specialiseren ben op het Frontend Development, komt een terminal vaak om de hoek kijken. En dan is zo'n CLI van Heroku wel heel erg handig om snel je app te deployen en kleine aanpassingen te doen. Ik zal je in dit artikel uitleggen hoe je deze CLI gebruikt en waarom die zo fijn is. Enjoy!


<img src="https://cdn.icon-icons.com/icons2/2699/PNG/512/heroku_logo_icon_169035.png" width=300px />

[Bron](https://icon-icons.com/nl/pictogram/heroku-logo/169035)

## Wat is deploy omgeving?

## Deploy
Wanneer je bezig bent met het bouwen van je toffe applicatie wil je natuurlijk wel dat je je app kan laten zien aan andere mensen. En zonder dat je het project hoeft te installen, uitpakken en runnen, kun je ook in een keer op een gemakkelijke en snelle manier de website _live_ in de browser bekijken. Ik vond dit de eerste keer een magisch moment :sparkles:, omdat ik voor het eerst mijn eigen applicatie live zag op internet. Het is leuker en sneller om het in de browser te laten zien.

Maar hoe doe je dat? Je zorgt er eerst voor dat je de Heroku CLI globaal op je computer hebt geïnstalleerd. Dit doe je met het commando:

```zsh
npm install -g heroku
```
## Creeër je eigen Heroku app omgeving
Nu je de Heroku CLI op je computer hebt staan, kun je beginnen met het creeëren van je eerste Heroku app omgeving. Met dit commando zorg je ervoor dat jouw repository gelinkt is aan een Heroku project dat jouw repository demonstreert. Deze stap kun je vliegensvlug doen door alleen het volgende commando uit te voeren:

```zsh
heroku create
```

Je hebt nu een Heroku omgeving die gekoppeld is aan je repository. Supervet! Laten we gauw doorgaan naar de volgende stap!

## Verandering doorvoeren
Als je weer een nieuwe verandering hebt gedaan in je applicatie, wil je dit natuurlijk pushen naar je live site. Dit doe je dan eerst met de normale standaard `git` commando's en vervolgens de heroku commando.

```zsh
 git add . && git commit -m 'Update app' 
 ```

 ```zsh
git push && git push heroku master 
 ```

 BONUS TIP: Omdat je steeds moet pushen naar zowel de GitHub repository als naar de Heroku branch, moet je steeds twee commando's uitvoeren. Ik vond dit zelf storend en te veel werk, dus daarom heb ik de twee commando's naar een command geconverteerd in de package.json op deze manier:

 ```js
"deploy": "git push && git push heroku master" // npm run deploy
 ```

 Hierdoor kan je gewoon een commando uitvoeren en heb je verder geen last van te veel commando's.

## De naam van je domein veranderen
Doordat je `heroku create` gebruikt, zorgt het ervoor dat het een random domeinnaam genereert. Deze is dan wel uniek, maar niet echt representatief als je het mij vraagt. Daarom adviseer ik je heroku domeinnnaam te veranderen naar de naam van jouw applicatie. Dit is eenvoudig op te lossen door dit commando uit te voeren:

 ```zsh
heroku apps:rename yourProjectName
 ```


## .env configuratie
Zoals je weet kan een applicatie verbonden zijn met een database of heeft het toegang tot een API waarvoor hij een private API-KEY nodig heeft. Deze waardes sla je zelf op in het `.env` bestand. Dit bestand is niet voor anderen zichtbaar als je deze in je `.gitignore` zet. Hierdoor ziet Heroku ook niet wat je waardes zijn in de .env en daardoor zal jouw app gaan crashen. Daarom is het van groot belang dat je deze variabelen in de Heroku `config vars` zet. Om te kijken welke variabelen al hierin staan voer je het commando uit:

```zsh
heroku config
```

 Om bepaalde variabelen hierin te zetten, zul je dit commando uit moeten voeren:
```zsh
heroku config:set ENV_VAR=value
```

Om vervolgens die specifieke variabele te zien, gebruik je dit commando:
```zsh
heroku config:get ENV_VAR
```

En als je natuurlijk deze variabele wil verwijderen, voer je dit commando uit:
```zsh
heroku config:unset ENV_VAR
```

## Troubleshooting
### Jouw site bekijken!
Jouw deployde applicatie kun je heel gemakkelijk bezoeken door alleen dit commando uit te voeren:
```zsh
heroku open
```
### Errors
Er gebeuren in het begin en soms tussen developen door wat errors, wat je dan te zien krijgt is dit:

<img src=https://user-images.githubusercontent.com/1116129/46592136-865df100-caf2-11e8-99e9-825615d73999.png width=400px />

Je zult dan dit commando moeten uitvoeren in je terminal en deze logt dan de error, waardoor je lekker aan de slag kan gaan met het debuggen ervan:

```zsh
heroku logs --tail
```

Trouwens, als je hier echt niet uitkomt, kun je altijd nog naar de site van Heroku om de server-logs en de client-logs te bekijken. Dit is erg inzichtelijk gemaakt en hierdoor snap je een stuk beter hoe zo'n platform als Heroku werkt.


## Conclusie
Dat was het installatieproces van het deployen van jouw applicatie naar Heroku via de Heroku CLI! Dat was niet moeilijk toch? Al zeg ik het zelf. Ik zou je echt willen adviseren vaker de terminal te gebruiken en ook zeker de CLI's van verschillende libraries, packages and deploy services te gebruiken. Dit gaat je een hele hoop tijd kosten om door bepaalde GUI's heen te gaan. Als laatste wil ik je aanmoedigen je eerstvolgende applicatie te deployen via een CLI en dan kijken of alles goed gaat. Zo niet? Dat maakt niet uit, want we maken allemaal fouten en komen er uiteindelijk toch allemaal weer goed uit, als je maar deze documentatie en de errors goed blijft volgen.


## Bronnen
- [Heroku](www.heroku.com)










