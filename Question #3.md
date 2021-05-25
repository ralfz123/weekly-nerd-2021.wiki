# Q: Wat viel op en/of wat heb je geleerd/openbaring?
Question to be answered
You have been knocking on code 24/7 for 3 months now. Hopefully, you have learned a lot, you have been challenged regularly, you know (even better) where your limits are and how you can and want to develop further as a "frontender". Or not ...

In the different courses you have taken, techniques and methods have been discussed that a "real" frontender also does: prototypes, experimentation, complicated code, simple code, research, testing, reading, documentation, and a lot of HTML, CSS, and JS, on the client and the server. Which topics have impressed you the most? A guest speaker or a test? An insight during a Discord session with one of the student assistants? For each subject, write what you have learned and what you will bring with you as a frontender.

## Web App From Scratch
>[_Related project_](https://github.com/ralfz123/CATCH-YOUR-LAUGH)


TRANSLATE :fire: :fire: :fire: 

Voordat ik aan deze cursus begon, wist ik niet hoe parameters werkten. Ik wist niet wat ze deden en waar ze handig voor waren. Toen ik mijn eigen app ging bouwen en voor het eerst zelf moest uitvogelen hoe ik data van een API moest fetchen heb ik dit goed onder de knie gekregen. Ik moest natuurlijk data ophalen uit de API door middel van een functie. Vervolgens had ik die data nodig voor het filteren van de data en daarna die data renderen voor de client in de browser. Daarvoor kan je niet steeds een functie in een functie schrijven. Dat is niet DRY, je creeërt het waterfall effect en het is ook niet goed voor je _codeflow_.

Overigens heb ik leren asynchronous programmeren. Ik snapte het eerst nooit lekker, maar op het moment dat je data ophaalt uit een API moet je het wel asynchronous doen, omdat je erop moet wachten. Dit heb ik dus toegepast met `async await`.

Bovendien heb ik ook ES6 modules toegepast. Ik wilde altijd zo graag mijn code netjes op orde hebben en overzichtelijk krijgen. Echter geloof ik erin dat dit niet kan zonder modules, of je moet heel weinig JavaScript code hebben. Dé oplossing hiervoor zijn ES6 modules. Met de komst van ES6 modules kun je je code opsplitsen in verschillende code files, maar de variabelen en functies kun je wel in elk code file importeren. Na de implementatie hiervan was mijn code een stuk overzichtelijker dan eerst. De 1000 lines aan code zijn opgesplitst in 8 files met iedere zijn eigen filename waardoor het goed te structuren is.

Ook heb ik een mooie library leren kennen genaamd Routie, waardoor je heel gemakkelijk een krachtige hash-router kan implementeren voor relatief kleine apps.

Folder structure img


## CSS to the Rescue
>[_Related project_](https://github.com/ralfz123/css-to-the-rescue-2021)
When I first started making website's I used classes or IDs for everything that I wrote. I had no knowledge about how I can optimise this. But with the lessons I followed during the CSS to the Rescue course, I become to the revelation that its not neccesary to always use classes or IDs to style elements. It was the goal to not using any classes or IDs, so sometimes you will have complex declarations that you've never used before. This declarations looks like `article:nth-child(2)`. These are selectors which you can use to select each element from the DOM. They can be really complex and the principle _specificity_ is then the thing that can be influence it.

Also global variables was new for me. You declare for example color codes, font families, font sizes and width's in variables. So you can reuse them for multiple times and your project is then ordened.

Style sheets like darkmode, print stylesheets were also new for me, but are an excellent thing that can improve the UX a lot! I worked for the first time with `prefers-color-scheme`, so my app listens to de system settings for light or dark mode and it activates the light or dark mode.

Animations and transition can make an app really cool and smooth. So `@keyframes` is the thing I really enjoyed this course in combation with `filter:skew()`.

(- programmeren)

## Progressive Web Apps
>[_Related project_](https://github.com/ralfz123/CATCH-YOUR-LAUGH--PWA)
During this course I learned a lot new things about how to make a Progressive Web App from a plain JS coded app. The things I was impressed about were the service worker (cache), offline serving pages, installing the app (save to homescreen) and optimising the performance. I won't dive into on all these subjects, but I will highlight some of those.

- Service worker 
cache, offline

- instal app
manifest (easy)

- opisitmg peromnce
devtools tab Network and Lighthuse

learned:   
- Service worker
- visited pages in cache bezoeken wanneer offline
- offline page --> verbeterde UX
- destructering parameters
- optimaliseren van performance
- inslling app (manifest)

## Browser Technologies
>[_Related project_](https://github.com/ralfz123/iPic-BT-2021)
During this course I learned a lot about what browsers there are, what browsers are and the difference between the browsers in the course of the years. Progessive Enhancement is a principle that is well-described in this course and there are a certain things I find cool about it. Such as: ......... . Accessibility is also a term that is well writen in this course, and in my opinion these two terms can be nicely fused together. 

Browser Technologies is one of the hardest courses in my opinion because you need to think differently than before. Progressive Enhancemtn is a way of thinking. I wasn't similar with thinking like in this way, so I find this course very hard.


Thinking about what loop to use, what functions, and what operators to keep everything balanced for all browsers. Looking at what browser supports gave me a better overview of what a specific browser is capable of and how outdated it was. Also, Javascript is supported differently and CSS, and the writing fallback for CSS was something new for me, I had never thought of writing this in CSS because some old browsers were outdated. This was a good insight for me to write the CSS/javascript better as that most browsers can use it.

Also supporting browsers with javascript disabled was a puzzle, sometimes it was difficult to make something that already worked with javascript without javascript, but eventually, it worked with and without javascript.

## Real Time Web
>[_Related project_](https://github.com/ralfz123/real-time-web-2021)

lijst:  
- compleet nieuwe techniek voor mij
- Realtime chatbox maken 
- super gave communicatie
- client -> server communicatie
- gaaf dat het dynamisch kon

## Human Centered Design
>[_Related project_](https://github.com/ralfz123/human-centered-design-2021)
Meer design vak, maar super gaaf om iets tailor  made te maken en wekellijks te testen met een gecodeerd prototype.

lijst:  
- tailor made
- 1 persoon gericht
- accsilbitly feature bouwen voor een export in het vak


<!-- *********************
Web app from Scratch
While making the assignment of WAFS, I thought to myself why are we doing it like this and why is my API key public, everyone can steal my key now and making new requests over and over which can cause to rate limit. I've learned within this course that splitting your code is the best way to write code if your code is bigger and bigger, recalling some functions that you've written earlier (re-usable). Also, I've learned something new about a hash router that I've never heard of earlier, this is quite powerful for smaller apps to use!

CSS to the rescue
When I first started making website's, I was used a class or ID for everything that I wrote, with CSS to the rescue it has come clear that it is not necessary to do this, within this course it was the goal to not using any classes or id's so sometimes you will have weird declarations that you've never used before such as:

:nth-child(1)

:last-of-type
and much more, this gave me an insight of this was the best way to do it, or it was something to think about if you need classes or ids for everything. I've come to the conclusion that it could be handy if the section/div or w/e is scoped and not used in components, you can better style it with classes if you have to re-use that certain piece of code, it gives a better overview and everyone will understand what the CSS code does. If you are not using classes or id's it can be tricky to read the CSS code, also you will have not really an idea of where that section/div is placed within the DOM.

Progressive web app
Everything that we've learned is handy for PWA, PWA is actually almost the same that we've made before (WAFS) but this was serverside instead of clientside. The one thing that new for me was: the service worker, with this service worker I was able to make the website even work offline, with the power of browser caching I was able to cache the browser that the user visited, and re-open the cache when the user seemed to be offline. This is really powerful when you are creating websites where the internet connection is not that great or even not available.

Browser Technologies
Browser Technologies is one of the hardest courses in my opinion because you need to think differently than before. Thinking about what loop to use, what functions, and what operators to keep everything balanced for all browsers. Looking at what browser supports gave me a better overview of what a specific browser is capable of and how outdated it was. Also, Javascript is supported differently and CSS, and the writing fallback for CSS was something new for me, I had never thought of writing this in CSS because some old browsers were outdated. This was a good insight for me to write the CSS/javascript better as that most browsers can use it.

Also supporting browsers with javascript disabled was a puzzle, sometimes it was difficult to make something that already worked with javascript without javascript, but eventually, it worked with and without javascript.

Real-time-web
Real-time-web was a cool course, I've learned a lot during this course, it began with a simple chat app. I thought that it was more difficult to make something like that, but it turned out that it was actually pretty simple to make something like that, now that I know the basics of sockets this might come in handy for later when I am creating an app for my self with for example a chat page, where you can chat with people in different rooms, etc.

human-centered design
I think the guest lecture of Johan Huijkman was one of the best lectures I've had for a couple of reasons: I thought that checking boxes for web accessibility was the best that you could do for people who have problems navigating through the web, but Johan told us that even if you check all the accessibility boxes your website is still not accessible for everyone.

This has come clear when I was testing with Marijn that the best solutions for accessibility are still not enough for someone with a 'handicap' -->