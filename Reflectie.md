# Reflectie

## Web App From Scratch

### User Interface

_You design, build and test the user interface by applying interface design principles_

We hebben ons design verschillende keer getest en besproken bij de Design Reviews. We zijn direct aan de slag gegaan met het ontwerpen van de schermen in Figma, iets wat niet direct wordt aangemoedigd hier op de minor, waar juist wordt aangeraden om meteen het in CSS uit te werken.

Ik vind het fijner om eerst het design uit te werken zodat je je daarna volledig om de code kan richten en niet allebei te gelijk moet doen en ook konden we daardoor al heel snel feedback krijgen bij de Design Reviews.

Voor ons idee hebben we veel design principes toegepast, door een goede structuur aan te brengen in de pagina's met verschillende header, aparte blokjes en kleur die aansluit bij het onderwerp 'duurzaam opladen'. Als feedback kregen we ook dat de app een bepaald soort vertrouwen uitstraalt, wat ook ons doel was met de app, we spreken immers een oudere doelgroep aan met elektrische auto's.

De kleur viel wel in de smaak, maar het contrast daarentegen niet. Van dichtbij is het wel te lezen, maar vooral bij de oudere doelgroep kan dat contrast lastig zijn. We hebben het wel geprobeerd met een andere kleur groen, maar dat voelde al snel wat duffiger.

### Code structure

_You write modular, consistent and efficient HTML, CSS and JavaScript code by applying structure and best practices. You manage state for the application and the UI_

Dit was het eerste project gemaakt met Svelte, met behulp van Svelte kan je je pagina's apart maken met iedere pagina een eigen JS en CSS. Modulairder dan dat ga je het niet krijgen. We hebben ook geprobeerd zo semantisch mogelijke HTML te schrijven, op sommige momenten dachten we daar minder over na, zoals bij de vergelijkingen daar hadden we `div`'s gebruikt voor de aparte containers. Dit hadden we beter kunnen aanpassen naar `li` omdat het natuurlijk een lijst is van vergelijkingen.

De zero state is het beginscherm waar de gebruiker voor het eerst komt, hier staat dus een korte uitleg over wat onze applicatie doet. Het fetchen van de data hebben we met behulp van endpoints gedaan, dit gebeurt op de server en hierdoor is een loading state onnodig. Een errorstate hebben we niet direct geimplementeerd, de gebruiker kan daarentegen niet gelijk zijn locatie delen, hier staat een korte timeout op zodat er niet een undefined naar de server wordt gestuurd.

### Data management

_You understand how you can work with an external API using asynchronous code. You can retrieve data, manipulate and dynamically convert it to structured html_

Dit is wel gelukt, we hebben diverse API's gebruikt (staan in de README). In het begin was het nog wel even puzzelen hoe te gebruiken, maar we zijn er uit gekomen. Wat ik nog wel soms lastig vind is werken met Promises om de data uit een async functie op te slaan in een variable.

### Project

_Your app is working and published on GitHub Pages. Your project is thoroughly documented in the `README.md` file in your repository._

We hebben het project gedeployed met Vercel, ik had een video gezien over dat Svelte heel makkelijk samengaat met Vercel, de bedenker van Svelte heeft zich vorig jaar ook aangesloten bij Vercel. Vercel is een platform voor frontend frameworks en statische websites waar je makkelijk je website kan deployen.

Voorheen gebruikte in Heroku, naast dat Heroku best traag kan zijn, is het deployen denk ik nog nooit foutloos verlopen. Met Vercel was het binnen nog geen 5 minuten gelukt om het succesvol te deployen met de GUI. <https://vercel.com/docs>

## CSS To The Rescue

### Je kunt experimenteren met (voor jou) nieuwe css-technieken - om de mogelijkheden op waarde te schatten en te gebruiken waar gepast.

Tijdens dit project heb ik voor het eerst gewerkt met `scroll-snap-type`, dit hebben we toegepast op de vergelijkingen pagina.

### Je hebt begrip van de volle kracht en mogelijkheden van CSS. Je laat zien dat CSS meer kan dan allen web pages 'stylen'.

Ja, we hebben Custom Properties toegepast voor het vergelijking scherm bij de animaties en verschillende soorten scrolling uitgeprobeerd.

### Je hebt begrip van de interactie-technieken van CSS (en HTML). De UX is aangenaam bruikbaar binnen de gekozen context(en).

Wij vinden van wel.

### Je hebt begrip hoe progressive enhancement elegant toe te passen. Je laat zien dat je cascade, inheritance en specificity kunt toepassen.

Zie het kopje [Student laat zien hoe Progressive Enhancement toe te passen in Web Development.](#student-laat-zien-hoe-progressive-enhancement-toe-te-passen-in-web-development)

## Browser Technologies

1. Browser Technologies onderzoeken en implementeren als enhancement. Zodat alle gebruikers, met alle browsers, in iedere context minimaal de basic functionaliteit te zien/horen/voelen krijgen.

### Student kan de core functionaliteit van een use case doorgronden

We hebben gekozen voor de user story 'Als elektrisch rijder, wil ik weten hoeveel fossiele elektriciteit er uit de laadpaal komt waar ik naast sta, zodat ik weet hoe (on)duurzaam dat is.'. De core functionaliteit is dus dat informatie kan krijgen over een laadpaal waar je bij staat (of mogelijk nog gaat bij staan, met de laadpalen in de buurt). Dat zit in de applicatie, zelfs als je scanner het niet doet om wat voor reden dan ook kan je alsnog de laadpaal als je toestemming geeft om je locatie te gebruiken.

### Toegankelijkheid: De user experience is goed

De UX is prima, we hebben een duidelijke journey voor de gebruiker uitgestippeld en het ligt allemaal voor de hand hoe het werkt. Wel hadden we nog kunnen werken aan het contrast van de witte letters op de groene achtergrond. Die komt namelijk niet door de contrast checker.

### Readme: In de beschrijving van het project staat een probleemdefinitie, hoe het probleem is opgelost en een uitleg van de code.

In de README staat onze user story en design challenge met het probleem, gevolgd door een beschrijving van de applicatie en hoe die inspeelt op het probleem. Ten slotte welke API's we hebben gebruikt met een code uitleg en linkjes naar de codesandboxes.

2. Progressive Enhancement: Leren over wat Progressive enhancement is en hoe dit toe te passen.

### Student kan uitleggen wat Progressive Enhancement is.

_Progressive enhancement is het concept waarbij je website werkt op de meest fundamentele en simpele webtechniek (HTML) en vervolgens voeg je steeds een nieuwe "laag" toe, de CSS en Javascript. Door progressive enhancement kan je website gebruikt worden door zoveel mogelijk gebruikers maar biedt het ook nieuwere browsers een betere ervaring._

Bron: <https://markvheusden.github.io/team-gitaar/>, waar ik onderdeel van was bij de eerste opdracht van BT.

### Student laat zien hoe Progressive Enhancement toe te passen in Web Development.

**Functional Layer**
Zonder CSS en JS werkt de applicatie nog steeds, de data wordt namelijk serverside gefetcht. De animatie bij de vergelijkingen werken niet meer, dat is omdat we custom properties meegeven met Javascript, wel is de vergelijking alsnog leesbaar. Alles is ook nog leesbaar, je kan alleen geen toegang geven omdat die knop disabled is en als je javascript is uitgeschakeld kan je sowieso niet je locatie delen.

<img width="302" alt="Schermafbeelding 2022-06-20 om 23 54 33" src="https://user-images.githubusercontent.com/74155415/174682264-80c3920f-1928-41f5-bea9-ff49155fbcbc.png">
<img width="302" alt="Schermafbeelding 2022-06-20 om 23 54 09" src="https://user-images.githubusercontent.com/74155415/174682266-f288bba6-2cc5-4caa-87e4-58b20a230a0a.png">
<img width="302" alt="Schermafbeelding 2022-06-20 om 23 55 54" src="https://user-images.githubusercontent.com/74155415/174682330-f23b0664-8604-4644-9ebb-42456cf523f7.png">

**Usable Layer**
Zoals ik zei werkt alles in principe, behalve de vergelijkingen, je locatie delen en de QR scannen (zijn beide native js API's). Als fallback op niet de QR code kunnen scannen, hebben we een standaard een lijst van locaties in Midden-Nederland. Als we nog tijd hebben willen we een zoekbalk implementeren zodat je nog makkelijk locaties kan vinden en je bijvoorbeeld een straatnaam hebt.

**Pleasuable Layer**
Nu werkt alles, en is de experience nog fijner, je kan QR codes scannen, je locatie delen en de visualisaties werken op de pagina van de vergelijkingen. In de toekomst is het een goed idee om een bookmark knop te plaatsen in de applicatie, dit kan je makkelijk werkend maken met Local Storage wat de experience nog meer verbetert.

3. Feature detection: Wat laat je zien als een browser of gebruiker 'enhancement' niet kan tonen of zien? Hoe doe je Feature Detection en wat doe je als een techniek niet werkt?

### Student kan uitleggen wat Feature Detection is.

Met Fetaure Detection kan je checken of een bepaalde feature aanwezig is in de browser van de gebruiker, dit kan je makkelijk doen aan de hand van if else statements. [Bron van de onderstaande code](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API#feature-detecting_localstorage)

```js
if(window.localStorage!==undefined){
    storageAvailable = (type) => {
    let storage;
    try {
        storage = window[type];
        var x = '__storage_test__';
        storage.setItem(x, x);
        storage.removeItem(x);
        return true;
    }}else{
    console.log('Local Storage wordt niet ondersteund')
    }
}
```

### Student laat zien hoe Feature Detection kan worden toegepast in Web Development.

We hebben niet direct toegepast als onderstaand voorbeeld, wel hebben we een soort fallback door een standaard lijst te tonen van Midden-Nederland. Met feature detection zou dat er zo uit zien:

```js
if ("geolocation" in navigator) {
  navigator.geolocation.getCurrentPosition(function(position) {
  }) else {
    // Lijst van laadpalen in Midden-Nederland
  }
}
```

We hebben ook de knop disabled gemaakt als default met een grijze achtergrond, dus wanneer je javascript uitstaat blijft die knop ook uitstaan zodat het ook duidelijk is voor de gebruiker dat die knop niet werkt.

## Progressive Web Apps

### Project

_Your app is published and can be accessed using the browser. Your project is thoroughly documented in the README.md file in your repository. Included are an explanation of client- server rendering, an activity diagram including the Service Worker and a list of enhancements to optimize the critical render path implemented your app._

De applicatie is gepubliceerd op [hoe-fossielvrij-is-deze-laadpaal.vercel.app](hoe-fossielvrij-is-deze-laadpaal.vercel.app) en een README staat ook in de repo. Hieronder wordt uitgelegd hoe serverside dingen hebben gedaan, en welke dingen clientside. We hebben er voor gekozen om geen Service Worker te implementeren omdat dit een prototype is, wel hebben we een aanbeveling gedaan van hoe je een Service Worker zou kunnen implementeren.

### Serverside rendering

_You’ve implemented serverside rendering and have articulated how it works and why you should want it._

Met behulp van Sveltekit kunnen de HTML pagina's gerenderd worden op de server, dit zorgt ervoor dat je applicatie sneller en dynamischer is dan wanneer je het clientside rendert. JSON Data uit de verschillende API's worden vervangen door 'echte' waardes die de browser begrijpt.

De native browser API's zoals de Barcode Detector en de Geolocation worden daarentegen wel op de client gedaan, dit zou namelijk nogal spannend zijn al zou de server daar invloed op hebben.

### Service Worker

_You’ve implemented a usefull Service Worker and show it’s working in an activity diagram._

Zoals net benoemd hebben we ervoor gekozen om geen Service Worker te implementeren. Als aanbeveling is er wel een mogelijkheid om dit te doen om bijvoorbeeld push meldingen te sturen naar de gebruiker wanneer de beste tijd is om op te laden, dus met zo min mogelijke fossiele brandstof

### Critical render path

_You’ve enhanced the critical render path for a better runtime or percieved performance in multiple ways and have described how you managed to do this._

We hebben niet zo zeer over nagedacht.

## Real-Time Web

### Project

Zie de andere Project kopjes.

### Complexity

_You’ve implemented enough real-time functionality for us to test your comprehension of the subject. A lot of functionality is self-written. You are able to manipulate online examples live._

We hebben in onze applicatie er voor gekozen om geen sockets erin te vewerken, simpelweg omdat het niet aansluit bij ons concept. Een manier om sockets te gebruiken in de applicatie zou zijn door de data real-time te laten zien, maar is eigelijk ook niet mogelijk omdat de API de data per uur laat zien.

### Client-server interaction

_By interacting with the app, a user can influence the data model of the server in real time by directly modifying data OR by influencing API requests between server and source. The student has set up the data manipulations._

Door middel van een QR code scannen (clientside) doet de gebruiker een API request die van de server naar de Shell Recharge API gaat. Dat gebeurt real time.

### Data management

_The server maintains a data model and each client is continuously updated with the correct data._

NVT

### Multi-user support

_Multiple clients can connect to the server. Interaction works as expected and is not dependent on the number of clients. You can explain how your app approaches this._

De applicatie is gebouwd voor als je informatie wil over een elektrische laadpaal, daar komt dus geen onderlinge interactie tussen gebruikers bij kijken.

## Human Centered Design

### Readme

Zie de andere Readme kopjes.

### Design Principles

_Student laat zien hoe de Exclusive Design Principles zijn toegepast in het ontwerp. De principes study situation, prioritise identity, ignore conventions en add nonsense zijn goed uitgelegd. Aan de hand van de principes wordt duidelijk gemaakt hoe deze hebben bijgedragen aan het verbeteren van het ontwerp._

In de eerste sprint zijn we meteen gaan nadenken over hoe we een lijst van laadpalen in de buurt kunnen laten zien, in eerste instantie dacht ik aan een map, dat lijkt het meest logisch. Maar voor automobilisten die op de weg zijn, is een map zeker niet handig kijken door de kleine iconen. Zo kwamen we al snel op het idee om gewoon een lijst met laadpalen te tonen.

### User Needs

_Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon. Er is een duidelijk en volledig user scenario geschreven dat antwoord geeft op de 4 w-vragen: Who? What? How? en Why?_

Onze gebruikers zijn mensen met een elektrische auto, ze zijn nieuwschierig geworden naar de QR code op de laadpaal waar ze aan het opladen zijn, misschien staan ze open voor om een meer bewuste keuze te maken in 'groen opladen' en wij proberen ze daarbij te helpen door middel van datavisualisaties.

### Testen

_Er is minimaal drie keer getest. Er is een verslaglegging van de tests gedaan waarin de test-opzet wordt behandeld en er is een duidelijke conclusie beschreven met do's en dont's over hoe je goed kan testen._

We hebben niet direct met onze doelgroep getest, mensen met een elektrische auto, maar wel wekelijks een Code & Design Review bijgewoond. Hierbij zijn verschillende dingen naar voren komen, hierover meer in het Procesboek en onder het volgende kopje Testresultaten.

### Testresultaten

_Aan de hand van de tests wordt duidelijk gemaakt hoe deze hebben bijgedragen aan het verbeteren van het ontwerp of hoe dit een volgende keer beter of anders kan._

Uit die Design Reviews hebben we nuttige dingen uitgehaald, maar niet alles hebben we in de applicatie gestopt (voornamelijk vanwege tijdsgebrek) zoals:

- De applicatie is nu vooral gefocust op 'straffen', bijvoorbeeld door te tonen hoeveel sigaretten je uitstoot. Maar deze vergelijkingen zijn er nog steeds, zelfs als je een schonere paal zou vinden en dus daadwerkelijk je best zou doen. We wilden zelf nog een blokje op het detailscherm van de charger met hoe goed je bezig bent ten opzichte van andere gebruikers als een soort 'beloning'.
- De vergelijkingen zijn goed uitgewerkt (vinden we zelf), maar om er een apart scherm van te maken door er eerst op te moeten klikken is misschien iets wat onnodig, hiervan zou je bijvoorbeeld ook de animatie in een blokje kunnen tonen op het detailscherm van de laadpaal.
