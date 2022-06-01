# Week 1

## Woensdag
### Gesprek met Robert
We hebben woensdagochtend met Robert een codereview gehad, hierin zijn een paar belangrijke dingen naar voren gekomen:
* Documentatie is belangrijk, maakt niet uit hoe, als het maar ergens zichtbaar is.
* Waarom is er voor Svelte gekozen, een duidelijke onderbouwing is een must (ook voor de opdrachtgever).
  * Handig voor rapid prototyping, opdrachtgever wil graag verschillende prototypes van het hele team
  * Leuk om een nieuw framework te leren

Iets voor het gesprek hebben Mark en ik besloten om samen te werken omdat we dezelfde user story hebben, met Sveltekit werken en tegen dezelfde problemen lopen. We hebben na het gesprek met Robert ook besloten wie wat voor de aankomende week gaat doen. Mark gaat aan de slag met de QR scanner en ik met de laadpalen in de buurt in een lijst krijgen.

Ik had de afgelopen week wat filmpjes gekeken over hoe Sveltekit werkt en ging gelijk aan de slag. Om te kijken wat de laadpalen in de buurt zijn heb ik eerst de locatie van de gebruiker nodig. Ik had dit stukje code al in vanilla javascript geschreven en probeerde het om te zetten, maar liep al snel tegen een error aan.

```javascript
let userLocation;

function getLocation() {
  navigator.geolocation.getCurrentPosition((position) => {
    let userLocation = { latitude: position.coords.latitude, longtitude: position.coords.longitude };
  });
}
```

Svelte herkende navigator niet, de oplossing hiervoor was om het in een onMount functie te zetten, zie [hier](https://svelte.dev/tutorial/onmount). Hij wordt de DOM eerst geladen en dan pas de function getLocation aangeroepen, dan is namelijk wel duidelijk voor Svelte wat navigator is.


