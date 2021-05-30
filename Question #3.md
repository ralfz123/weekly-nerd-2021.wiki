# Q: Wat viel op en/of wat heb je geleerd/openbaring?
Question to be answered
You have been knocking on code 24/7 for 3 months now. Hopefully, you have learned a lot, you have been challenged regularly, you know (even better) where your limits are and how you can and want to develop further as a "frontender". Or not ...

In the different courses you have taken, techniques and methods have been discussed that a "real" frontender also does: prototypes, experimentation, complicated code, simple code, research, testing, reading, documentation, and a lot of HTML, CSS, and JS, on the client and the server. Which topics have impressed you the most? A guest speaker or a test? An insight during a Discord session with one of the student assistants? For each subject, write what you have learned and what you will bring with you as a frontender.

## Web App From Scratch
>[_Related project_](https://github.com/ralfz123/CATCH-YOUR-LAUGH)

Before starting this course I didn't know how parameters worked. I didn't know what they did or what they were useful for. When I started building my own app and had to figure out how to fetch data from an API for the first time, I got the hang of this. Of course I had to fetch data from the API through a function. Then I needed that data to filter the data and then render that data for the client in the browser. You can't always write a function inside a function for that. That's not DRY, you're creating the waterfall effect and it's not good for your _codeflow_ either.

Incidentally, I learned asynchronous programming. I never understood it well at first, but the moment you retrieve data from an API you have to do it asynchronous, because you have to wait for it. So I applied this with `async await`.

In addition, I also applied ES6 modules. I always wanted to have my code neatly organized and clear. However, I believe that this is not possible without modules, or you must have very little JavaScript code. The solution for this is ES6 modules. With the advent of ES6 modules you can split your code into different code files, but you can import the variables and functions into any code file. After implementing this, my code was a lot clearer than before. The 1000 lines of code are split into 8 files, each with its own filename, making it easy to structure.

I also got to know a nice library called Routie, which makes it very easy to implement a powerful hash router for relatively small apps.

Folder structure
<img src="img/weeklymingle-3/folderstructure-wafs.png" width="300px" />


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

The service worker is a nice feature in PWA's, because the sw can organise which pages you have visisted as user. You can configure the "settings" of the sw by self writing the code. Firstly it was whole new for me and I had no expectations about it, but it's super handy! Also you can implement the _offline page_ feature (when your internet is broke). Then you need only the absolute paths to the pages and knowledge about how to code the feature.

You can install a PWA by registrating a `manifest.json`. In this file you write all meta stuff that the browser requires for making a homescreen component. So now if you've done this, you can install your app on every device. When you open the installed app, the browser default styling is gone and the app styling has taken over.
######  Example `manifest.json` ([_link_](https://github.com/ralfz123/CATCH-YOUR-LAUGH--PWA/blob/master/src/assets/manifest.json))
```js
{
  "name": "CATCH YOUR LAUGH",
  "short_name": "CYL 😹",
  "theme_color": "#2c28bb",
  "background_color": "#f7f7f7 ",
  "display": "standalone",
  "scope": "/",
  "start_url": "/",
  "icons": [
    {
      "src": "../icons/icon-72.png",
      "sizes": "72x72",
      "type": "image/png"
    },
    {
      "src": "../icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "../icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

The third thing I want to dive into is that you can optimise the performance of your app. This was completely new for me, so I was very excited how to deal with it. First I created build scripts, so the `.css` and the `.js` files were minified and compressed together, so it weighs less and that can optimise the performance of the app. And it does, because I checked the Lighthouse Tab in the DevTools in Chrome. Another ways of reducing file sizes which I not implemented were Critical CSS and Lazy Loading Images. These are both features that when the user is at the location in an app where are images and specific css, they were loaded in at that time. So the application hasn't to load all files at initial reload.

<img src="https://raw.githubusercontent.com/ralfz123/CATCH-YOUR-LAUGH--PWA/master/readme/15-4-v3.png" width=400px />

<!-- learned:   
- Service worker
- visited pages in cache bezoeken wanneer offline
- offline page , verbeterde UX
- destructering parameters
- optimaliseren van performance
- inslling app (manifest) -->

## Browser Technologies
>[_Related project_](https://github.com/ralfz123/iPic-BT-2021)

During this course I learned a lot about what browsers are, how many different browsers there are and the difference between the browsers in the course of the years. Progessive Enhancement is a principle that is well-described in this course, but it's very hard. Why? Because you need to think differently than before. Progressive Enhancement is a way of thinking and I wasn't familiar with thinking in that way, so I find this course very hard. Accessibility is also a term that is well writen in this course, and in my opinion these two terms can be nicely fused together. 

You have to think about all factors inside your project that can have influence on the PE. Think about what loop and functions you use to keep everything accessible for all browsers. For specific features how capable the browsers are, there is a nice website called [CanIUse](https://caniuse.com/) where you can check how the browser suppport for a specific feature is. The way of writing code in a PE way is hard, but also nice. Because you are first going to collect the features that all can be ruled by HTML. Later on you are thinking how it can be more easier and fancier by using CSS. At the end you are checking if some extra features can be build with JavaScript. This was new for me, but very impressive. I learned to write code in a way all browsers can support it and so all users can use my app ;) .

## Real Time Web
>[_Related project_](https://github.com/ralfz123/real-time-web-2021)

Real Time Web was a super nice course, because we implemented a, for me, new technique where there is a connection between client and server. It's called a _socket connection_. I learned a lot about this technique, because I never worked before with connections such as these. However I was struggling with the concept at the beginning (and I want so many features in it), I did not pass the assignment at first. After that I worked really hard to implement all features and criterium that was required for this assignment. For this I got a good pass.

I learned to make rooms where users can join, a chat box and message alerts to specific users and all users. I will take this with me to the future to make an app where you can share a lot of media to each others. Then I will build this with webRTC.

<!-- lijst:  
- compleet nieuwe techniek voor mij
- Realtime chatbox maken 
- super gave communicatie
- client -> server communicatie
- gaaf dat het dynamisch kon -->

## Human Centered Design
>[_Related project_](https://github.com/ralfz123/human-centered-design-2021)


This course was at the beginning a lot of work to figure out what was the purpose of it, because every student has another use case. I had to solve the problem with Closed Captions that Darice was experiencing on that moment. This was actually more of a tailord made design course than a technical course, because you have to design different things that Darice would like. To test this and make a prototype of it, it had to be coded. I learned to work with webVTT (Closed Caption implementation by webVTT API) and how to make something for a user that is physically disabled. Darice was deaf, but she is a frontend developer, so she knows a lot about all techniques and accessibility.

Every week we tested our more and more finetuned prototypes with Darice. I learned that I have to listen to what the user asks of me, but also to _not_ follow the guidelines and make some things I won't ever make before.