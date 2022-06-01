# Week 2

## Maandag
Maandag zijn we langs de Voorhoede geweest om onze voortgang te bespreken, ik had nog niet zo iets om te laten zien. Maar alleen de vraag hoe ik een API key kan krijgen van Shell om zo informatie te krijgen per paal. Die hadden zij niet en na het gesprek heb ik een mailtje gestuurd naar de API helpdesk van Shell. Ook kwam na het gesprek naar voren dat onze zes concepten vrij veel overlappen, in het begin is dat logisch, maar eind deze week of begin volgende week kijken we of we niet beter onze krachten kunnen bundelen. Dan ontvangt de opdrachtgever niet zes dezelfde applicaties in een ander jasje.

## Dinsdag
Dinsdag heb ik video's gekeken van de Net Ninja over Svelte en Sveltekit. Op aanraden van Koop heb ik eerst in vanilla js een fetch gedaan die alle laadpalen in de buurt ophaalt, vervolgens heb ik dat in Sveltekit gedaan en liep vrijwel tegen geen problemen aan. Het fetchen van Svelte werkt bijna identiek als normaal, alleen met een functie genaamd [load](https://kit.svelte.dev/docs/loading). De longtitude en latitude, oftewel de locatie van de gebruiker, haal ik aan de clientside op.

```javascript
export async function load({ fetch }) {
  const url = `https://ui-map.shellrecharge.com/api/map/v2/markers/${longitude - 0.05}/${longitude + 0.05}/${latitude - 0.05}/${latitude + 
               0.05}/15`;
  const response = await fetch(url);
  const data = await response.json();

  if (response.ok) {
    return {
      props: {
        data
      }
    };
  }
}
```

## Woensdag
### Gesprek met Robert
We hebben woensdagochtend met Robert een codereview gehad, hierin zijn een paar belangrijke dingen naar voren gekomen:
* Documentatie is belangrijk, maakt niet uit hoe, als het maar ergens zichtbaar is.
* Waarom is er voor Svelte gekozen, een duidelijke onderbouwing is een must (ook voor de opdrachtgever).
  * Handig voor rapid prototyping, opdrachtgever wil graag verschillende prototypes van het hele team
  * Leuk om een nieuw framework te leren

### Samenwerken
Iets voor het gesprek hebben Mark en ik besloten om samen te werken omdat we dezelfde user story hebben, met Sveltekit werken en tegen dezelfde problemen lopen. We hebben na het gesprek met Robert ook besloten wie wat voor de aankomende week gaat doen. Mark gaat aan de slag met de QR scanner en ik met de laadpalen in de buurt in een lijst krijgen.


### Navigator is not defined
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


