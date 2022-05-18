Ik begon met de bouwfase door de GitHub repository vanuit school te forken en een basic node applicatie op te zetten. Vervolgens heb ik hier de code van de vorige opdracht `performance-matters-serverside-optimization` naar de nieuwe opdracht gekopieerd. Dit heb ik gedaan, omdat ik bij deze opdracht de server-side van de Chippr.dev website al had geoptimaliseerd. Deze kon ik dus direct gebruiken in de huidige opdracht waarin ik mij ging bezig houden met de client-side optimalisatie van de applicatie. 

Vervolgens ben ik begonnen met het daadwerkelijk optimaliseren van de applicatie. Hiervoor ben ik bezig gegaan met de afbeeldingen die wij hadden gebruikt op de website van Chippr.dev. Ik heb deze afbeeldingen in nieuwe formaten aangeboden binnen de browser, omdat deze nieuwe formaten de afbeeldingen in kb's vele malen kleiner maken. Ik begon met het maken van een `picture` element in HTML. Hier heb ik vervolgens verschillende `sources` aan verbonden, afhankelijk van welk schermformaat en afhankelijk van of de browser `afiv`, `webp` of `jpg` ondersteund. Dit gaf een betere performance op het gebied van afbeeldingen, meer hierover is te lezen in het: [Optimalisatie Rapport]().

Na het optimaliseren van de afbeeldingen ben ik verder gegaan met het optimaliseren van de CSS, maar dit heb ik deze keer gedaan op de client. Ik heb namelijk gebruik gemaakt van CriticalCSS. Hiervoor heb ik eerst de CSS van het `Above the fold` gedeelte van mijn pagina gegenereerd. Dit heb ik gedaan door gebruik te maken van de NodeJS package, genaamd `critical`. Vervolgens heb ik voor de CriticalCSS een apart bestand aangemaakt en heb ik dit bestand op een bepaalde wijze ingeladen, zodat deze synchroon loopt met de DOM van de HTML.


## Code conventies

Ik maakte gebruik van een aantal basis principes voor het schrijven van comments, deze zijn als volgt:

### HTML (EJS)

In HTML maakte ik gebruik van de volgende comment: `<!-- Comment Naam -->`. Deze comment gebruiken wij voor elke section, wrapper en ieder ander element, hierdoor ontstaat er in onze optiek beter leesbare code en is de structuur van het bestand duidelijker.

### CSS

In CSS maakte ik gebruik van de volgende comments: 

<img src="https://github.com/boudewijnbout/saml-zelftestapp-campaign-website-flow/blob/main/assets/images/screenshot-big-comment-css.png">

Bovenstaande comment methode gebruikte ik om grote gedeeltes zoals een header of een nieuwe section af te bakenen in mijn CSS bestand. Ik vind dit persoonlijk erg fijn werken, omdat bij het scrollen door het CSS bestand je oog heel erg wordt getrokken door de grote comments, daarnaast kan je met het zoeken in het CSS bestand ook makkelijker vinden wat je zoekt door het grote comment blok.

Ik gebruikte in CSS ook de enkele regel comment: `/* Comment Naam */`. Deze gebruikte ik in dit project voor het aangeven van kleine dingen, zoals een child van een parent in CSS of voor een ander klein element wat geen groot comment block nodig heeft.