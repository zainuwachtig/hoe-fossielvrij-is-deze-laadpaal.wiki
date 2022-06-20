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
