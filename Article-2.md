###### Ralf | 31 mei 2021
# Power of CSS
In dit artikel wil ik het hebben over de kracht van CSS. Tot op heden wist ik niet dat CSS zo krachtig is, dat je er zelfs in kunt programmeren. Ik zal je in dit artikelen meenemen naar de openbaringen die ik heb ondervonden met CSS.

<img src="https://media3.giphy.com/media/13FrpeVH09Zrb2/200.gif" width=300px />


[Bron](https://giphy.com/gifs/css-13FrpeVH09Zrb2)

## Programmeren
Hoewel iedere beginnende Front-end Developer weet dat CSS voor styling purposes zijn, kan je er ook mee programmeren. Je kunt er dus voor zorgen dat je code _DRY_ is en blijft. Dit kan je namelijk doen met het gebruik van globale variabelen. Waarschijnlijk heb je er al een beeld bij, maar dit zijn variabelen die je globaal aanmaakt, zodat je ze op ieder moment in je CSS kunt gebruiken. Dat is tof, of niet? 😜

Ik zal je laten zien hoe dat er dan uit ziet:

```css
:root {
  --backgroundPrimary: #f7f7f7;
  --backgroundSecondary: #000000
  --font-headers: 'Quicksand', sans-serif;
  --font-body: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

```

Een voorbeeld om te laten zien hoe dat dan aan het einde van je project eruit kan zien: [bron](https://github.com/ralfz123/css-to-the-rescue-2021/blob/master/styles/main.css)

```css
:root {
  --color-white: #f0f0f5;
  --color-black: #1d1d21;
  --color-black-light: #202026;
  --color-red: #dc143c;
  --color-green: #90ea64;
  --color-green-two: #40851e;
  --color-blue: #4285f4;
  --color-orange: #ffa500;
  --color-darkblue: #4285f440;
  --color-cyan: #7ce0c4;
  --color-pink: #ea00ff;
  --gradient-color-orange: #ee7752;
  --gradient-color-pink: #e73c7e;
  --gradient-color-blue: #23a6d5;
  --gradient-color-green: #23d5ab;
  --rocket-color-base: #fff7e9;
  --rocket-color-components: #db143c;
  --font-header: 'Architects Daughter', cursive;
  --font-body: 'BioRhyme', serif;
  }

  ```

Dit zijn globale variabelen. Je kan ze, net als bij JavaScript, op iedere plek in je code gebruiken. Dit helpt je app schoon te houden en dat je niet hele tijd opnieuw hoeft te kijken welke kleur ook alweer die ene `section` moet worden. Zo ziet het gebruik van een globale variabele er dan uit:

```css
section {
    background-color: var(--backgroundPrimary)
    font-family: var(--font-headers)
}

```

Overigens kan je ook een stapje verdergaan. Bij programmeren denk ik meteen aan vermenigvuldigen en optellen. Dit kan namelijk ook met CSS! Hoewel ik hier niet erg veel ervaring mee heb, kan ik het je wel laten zien. Stel, je wilt je website super responsive maken en daarvoor wil je gebruik maken van de [`calc()`](https://developer.mozilla.org/en-US/docs/Web/CSS/calc()) functie in CSS. Dit is een functie binnen CSS die jou de mogelijkheid geeft om te rekenen. Je hebt een aantal globale variabelen gemaakt met bepaalde breedtes. Laten we eens even kijken:

```
:root {
    --defaultWidth: 50px;
    --wholePercentage: 100%
}
```
En met deze globale variabelen wil je steeds bepaalde elementen stylen, maar wel zo dat ze steeds binnen je viewport blijven. Dan zou je kunnen rekenen met de `calc()` bijvoorbeeld op deze manier:

```css
div {
    width: calc(var(--wholePercentage) * var(--defaultWidth))
}

```
Je kunt het zo gek niet bedenken, maar je kunt helemaal gek gaan met CSS programmeren. Zorg dus ervoor dat voordat je begint aan een project, je eerst goed gaat inventariseren wat het design is en hoe dat zich dan moet gaan verhouden in de browser. Maak op basis daarvan een lijstje met globale variabelen en functie berekeningen die goed van toepassing kunnen zijn binnen jouw applicatie.
## Animaties
Animaties. Je kan het zo gek niet bedenken, maar alle bewegingen, zowel eenmaal als oneindige, kun je maken met CSS. `@keyframes` is dan ook een fantastisch, handige en gebruiksvriendelijke tool om je animaties te maken. Het laat je elementen veranderen van de ene vormgeving naar de andere. Ik heb bijvoorbeeld de raket gemaakt die over heel het scherm een circuit aflegt en daarna weer netjes op zijn plek terecht komt.  Dit is gemaakt met `@keyframes` en `transition`.

<img src="img/weeklymingle-2/animation.gif" width=700px />

De code die hiervoor is gebruikt, staat [hier](https://github.com/ralfz123/css-to-the-rescue-2021/blob/master/styles/main.css#L230-L324)

```css
@keyframes tripToSpace {
  0% {
    transform: scale(0.5) rotate(0deg);
  }
  25% {
    transform: scale(1) translateY(0px) translateX(0px) rotate(0deg);
  }
  30% {
    transform: rotate(-2deg);
  }
  31% {
    transform: rotate(2deg);
  }
  32% {
    transform: rotate(-2deg);
  }
  33% {
    transform: rotate(2deg);
  }
  34% {
    transform: rotate(-2deg);
  }
  35% {
    transform: rotate(2deg);
  }
  36% {
    transform: rotate(-2deg);
  }
  37% {
    transform: rotate(2deg);
  }
  38% {
    transform: rotate(-2deg);
  }
  39% {
    transform: rotate(2deg);
  }
  40% {
    transform: rotate(-2deg);
  }
  41% {
    transform: rotate(2deg);
  }
  42% {
    transform: rotate(-2deg);
  }
  43% {
    transform: rotate(2deg);
  }
  44% {
    transform: rotate(-2deg);
  }
  45% {
    transform: rotate(2deg);
  }
  46% {
    transform: rotate(-2deg);
  }
  47% {
    transform: rotate(2deg);
  }
  48% {
    transform: rotate(-2deg);
  }
  49% {
    transform: rotate(2deg);
  }
  50% {
    transform: rotate(0deg);
  }
  60% {
    transform: translateY(100px);
  }
  70% {
    transform: translateY(-1000px);
  }
  74% {
    transform: translateY(-800px);
  }
  78% {
    transform: translateY(-600px);
  }
  80% {
    transform: translateY(-400px);
  }
  90% {
    transform: translateY(-300px);
  }
  95% {
    transform: translateY(0px);
  }
  100% {
    transform: scale(0.5);
  }
}
```
Met animaties kan je dus heel ver gaan. Het is een aanrader om op internet rond te gaan zoeken voor CSS animatie challenges en dan proberen die animaties na te maken.

## Selectors
Komt het jou ook voor dat je wel eens classes of IDs gebruikt voor styling doeleinden? Ik heb dat namelijk wel gehad. Ik maakte voor elk HTML element een class aan en die ging ik dan stylen zodat mijn element mooi was gestyled. Hoewel het design super sick was in de browser, keek ik naar mijn CSS code en zag ik alleen maar classes en IDs staan. Toen kwam er tot mij door dat dit misschien niet helemaal de bedoeling was. Op het moment dat ik het vak CSS to the Rescue volgde bij de minor Web Design & Development, was het een vereiste om  bij de eindopdracht geen gebruik te maken van classes en IDs. Op het eerste gezicht leek mij dit onmogelijk, totdat ik hoorde van CSS Selectors. 

Selectors zijn bepaalde stukjes code in CSS die door middel van de structuur te noemen je het juiste HTML element te pakken krijgt, waardoor je die kan stylen. Hiervoor heb je dus geen _onnodige_ classes of IDs nodig. Zo'n selector kan er zo uit zien:

```css
body > header h1:hover ~ div:first-of-type div:nth-child(5) {
    /* some css rules */
}
```
[Hier](https://www.w3schools.com/cssref/css_selectors.asp) staat een lijstje met CSS selectoren die je kan gebruiken, zonder gebruik te hoeven maken van classes en IDs. Nadat mij dit is aangeleerd ga ik nooit meer onnodig gebruik van classes en IDs maken, als je ook de beschikking tot selectors hebt.

Hoewel dit super werkt, moet je wel letten op specificity. Dit is een principe die gaat over hoe element genest zijn en hoe je dat dus noemt in de CSS. Dit kan namelijk soms tegen je zin in werken, dus wees altijd alert op hoe je je CSS opschrijft.


## Overzichtelijkheid
CSS code bestaat vaak maar uit een `.css` bestand. Dat bestand kan soms wel duizenden regels lang worden. Dan is het wel de noodzaak, vind ik, om daar overzicht in te brengen. Stel jouw app bestaat uit vier pagina's, zorg er dan voor dat je dat overzichtelijk terug laat komen in de css bestanden. Een manier om dit aan te pakken is het vermelden van comments. Net zoals bij JavaScript vermeld je in je css ook code comments. Dit kun je doen op een overzichtelijke manier om de delen van je pagina te vernoemen in elke comment, bijvoorbeeld zo:

```css
/* *********************************************** */
/*                     HEADER                      */
/* *********************************************** */

body > header {
  margin: 0 auto;
  transition: 0.2s;
  width: 100vw;
  height: 100vh;
  position: relative;
}

/* *********************************************** */
/*                     MAIN                        */
/* *********************************************** */

body > main {
 background-color: black;
 color: white;
 border-radius: 10px;
}

```

Je kan hier oneindig veel in doen en ik houd ervan om op deze manier mijn css code te ordenen. Dat is fijn voor mijzelf als ik iets zoek, maar ook voor een andere developer.

Een andere manier om dit aan te pakken is het opdelen van de css in meerdere css bestanden. Zo kun je een css bestnad maken per pagina of je haalt bijvoorbeeld de animaties los van de main css bestand en die zet je appart in een los css bestand.

## Drukke animaties
Op het moment dat je te veel animaties tegelijkertijd op je website laat draaien, gaat de GPU van de computer trager worden. Hij heeft veel te verduren en het vreet energie. Dit wil je niet op het moment dat er een gebruiker jouw applicatie gebruikt en zijn apparaat gaat enorm vastlopen waardoor hij de app sluit en het niet meer heropent. Ik heb zelf een voorbeeld hiervan die ik zelf gemaakt heb. De achtergrond beweegt en de kaartjes hebben ook een animatie. Mijn computer kon het in ieder geval niet aan, misschien de jouwe wel? Ik zal zeggen, probeer het uit! Klik [hier](https://ralfz123.github.io/css-to-the-rescue-2021/) om het voorbeeld te zien.

Dit wil je voorkomen en daarom kan JavaScript een goede uitweg bieden in het maken van animaties. `getBoundingClientRect()` is een functie binnen JavaScript om gemakkelijker animaties te maken. 

Hoewel dit een goed alternatief kan zijn, wil ik het wel even hebben over de verschillende onderdelen binnen web development. HTML is voor de structuur, CSS puur voor de styling en JavaScript puur voor de interactie. Het zit mij eigenlijk niet zo lekker als ik JavaScript zal/moet gebruiken voor styling doeleinden. JavaScript is ervoor bedoeld om de interactie te programmeren en de CSS voor de styling. Deze twee dingen zijn totaal verschillende aspecten binnen development en daarom zal het voor verwarring en overlapping zorgen als deze twee termen door elkaar gebruikt worden. Overigens kan het zo zijn JavaScript niet door elke browser ondersteund wordt of de `getBoundingClientRect()` functie wordt niet goed ondersteund. Dan denk ik gelijk aan Progressive Enhancement en dat kan ervoor zorgen dat dus de User Experience nadelig wordt aangetast en als digital designer wil je dit 100% voorkomen. Dus of je JavaScript voor styling doeleinden wil gebruiken, heb je zelf in de hand.