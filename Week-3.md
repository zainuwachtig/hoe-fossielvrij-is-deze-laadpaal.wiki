# Week 3

We hebben ons de eerste helft van de week gefocust op het afmaken van het ontwerp, zodat we de afgeronde versie konden laten zien bij de design review op woensdag.

## Design review
Ik heb de design review gedaan bij Vasilis, ik heb toen het Figma ontwerp laten zien omdat daar alles volledig in stond. Als feedback kreeg ik dat het er eigelijk allemaal wel goed uitziet. We zouden wel de primary kleur kunnen aanpassen om het contrast te vergroten, die is nu nog wat minimaal en geeft op alle checks een fail (https://webaim.org/resources/contrastchecker/?fcolor=FFFFFF&bcolor=4BCB8E).

Ook raadde Vasilis aan om gelijk aan de slag te gaan met css in plaats van eerst in Figma, zo kan je makkelijker dingen testen of ze werken en bijvoorbeeld animaties erin verwerken. Ik heb me toen ook verder verdiept in hoe we animaties kunnen verwerken in de applicatie. We willen een animatie doen door wanneer je op de detailpagina te vergelijkingen ziet en daarop tikt, waarbij er bijvoorbeeld allemaal sigaretten of plastic zakjes vallen.

Ten slotte kwam Vasilis nog met het idee om te kijken of er een directe manier is waarop je je CO2 gebruik kan verminderen. Door in ruil voor de gebruiker die aan het laden is er een aantal bomen voor te planten.

## Serverside fetchen
Ik ben de tweede helft van de week druk bezig geweest met hoe we serverside kunnen fetchen met Sveltekit.

Joost en ik hebben er samen naar gekeken en hij gaf als tip om te kijken naar [endpoints](https://kit.svelte.dev/docs/routing#endpoints), hij had hier zelf nog nooit mee gewerkt maar raadde het aan op basis van de documentatie. Ik ben toen [filmpjes](https://www.youtube.com/watch?v=NHWCtmmDIjo) gaan kijken over endpoints en dat bleek inderdaad precies te zijn wat ik nodig had.

Justus vertelde ook dat het sowieso een good practice is om het fetchen van een externe api niet op de pagina zelf te doen van de client, maar het denkwerk op de server (daar is die namelijk voor).

Het fetchen van charging stations ging goed, ik toonde hier een lijst van stations in Midden Nederland (als de gebruiker nog geen toegang had gegeven) en wanneer de gebruiker dan toegang had gegeven deed ik een post request van de locatie naar de server, dat ging ook goed. Alleen het opnieuw fetchen niet (op de post route dus). Dit bleek te zijn omdat ik het op de post route dataLocation noemde ipv data, terwijl ik `let data` exporteerde. Als tip van Jasper kreeg ik ook mee op de exports net zoals de imports bovenaan te zetten van je script.
 ```javascript
`async function sendLocation(userLocation) {`
		`const response = await fetch('api/ev.json', {`
			`method: 'POST',`
			`headers: {`
				`Accept: 'application/json',`
				`'Content-Type': 'application/json'`
			`},`
			`body: JSON.stringify(userLocation)`
		`});`
		`dataLocation = await response.json();`
`}`
export let data;
```

