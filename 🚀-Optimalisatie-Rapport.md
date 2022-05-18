# 🙋🏼‍♂️ Introductie

Dit document omvat een rapport van alle optimalisaties en hierbij bijbehorende aanpassingen van de Chippr.dev website. Dit rapport gaat over optimalisaties van zowel de client-side als de server-side. Er worden eerst beelden getoond waarop de applicatie nog niet geoptimaliseerd is, vervolgens worden er beelden getoond waarop de optimalisaties wel zichtbaar zijn. De optimalisaties zijn bij zowel de client-side en server-side met bepaalde technieken uitgevoerd en worden ook beschreven bij de optimalisatie resultaten.

# 🖥 Serverside Performance Optimalisatie

Ik ben begonnen met het optimaliseren van de server-side van de Chippr.dev website. Hierbij heb ik gebruik gemaakt van een aantal principes, namelijk: `Minifying`, `Caching` en `Compressie`.

<hr>

### ✋ Pre optimization

<img width="800" src="https://github.com/boudewijnbout/performance-matters-serverside-optimization/blob/main/public/images/Schermafbeelding%202022-04-29%20om%2012.28.27.png" />

In bovenstaande foto is te zien hoeveel bestanden er in totaal worden ingeladen bij het laden van de pagina. Ook word er getoond hoe groot elk van deze bestanden zijn in `kb`. Het was mij in bovenstaande foto nog niet bekend dat `jpg` geen perfect foto formaat voor op het web is.

- Grootte bestanden in totaal: `627kb`.
- Afgerond in: `172ms`.

<hr>

### 🗼 Lighthouse check

<img width="800" src="https://github.com/boudewijnbout/performance-matters-serverside-optimization/blob/main/public/images/Schermafbeelding%202022-05-11%20om%2010.38.24.png" />

In bovenstaande foto is een lighthouse check te zien van de overzichtspagina. Over het algemeen is dit een goed resultaat, alleen zijn er nog een aantal verbeteringen te halen op het gebied van afbeeldingen. Deze verbeteringen zijn toegepast en staan hieronder gedocumenteerd: 

- [Eindresultaat](https://github.com/boudewijnbout/performance-matters-chippr.dev/wiki/%F0%9F%9A%80-Optimalisatie-Rapport#-optimalisatie-eindresultaat)

## 🤘🏼 Server Side Optimalisaties

### 📦 Minifying
Ik heb ervoor gekozen om al mijn CSS bestanden te minifyen, omdat ik zag dat deze beide uit 266 bytes bestonden dit leek mij een getal wat ik makkelijk naar beneden kon brengen door mijn bestanden kleiner te maken. Daarnaast krijg je hier natuurlijk ook betere performance van.

Ik heb mijn CSS geminified door gebruik te maken van PostCSS. Ik heb eerst mijn CSS bestand ingeladen en hier vervolgens een node commando bij geschreven wat er voor zorgt dat er een nieuw `.min.css` bestand word aangemaakt. Deze kon ik dan in mijn `head` van de view linken en dit scheelde immens veel in de grootte van het bestand.

<hr>

### 🛣 Code splitting
Ik heb helaas in dit project geen gebruik kunnen maken van code-splitting, omdat ik geen gebruik heb gemaakt van client-side JavaScript.

<hr>

### 📬 Caching
Ik heb op alle requests een cache tijd van één dag gezet. Ik heb voor één dag gekozen, omdat het enige dynamische van de Chippr website de projecten zijn. Ik kan mij daarnaast niet voorstellen dat Chippr heel vaak een nieuw project op de website wil zetten. Misschien is één dag teveel, maar dat zou getest moeten worden als use-case.

<hr>

### 🤏 Compressie
Ik heb voor de compressie van mijn project gebruik gemaakt van de express compression package. Ik heb voor deze package gekozen, omdat deze eenvoudig te gebruiken was en een naadloze integratie heeft met ExpressJS.

<hr>

### 🚀 Serverside resultaat

<img width="800" src="https://github.com/boudewijnbout/performance-matters-serverside-optimization/blob/main/public/images/Schermafbeelding%202022-05-04%20om%2013.28.31.png" />

Zoals op bovenstaande foto te zien is, hebben de door mij genomen stappen enorm geholpen in het optimalizeren van de website. Het aantal resources is zelfs  2 keer zo klein geworden.

- Grootte bestanden in totaal: `342kb`.
- Afgerond in: `363ms`.


# 👨‍👩‍👦 Clientside Performance Optimalisatie

Nadat ik de serverside van de applicatie had geoptimaliseerd ben ik begonnen met het optimaliseren van de clientside van de applicatie. Hierbij ben ik begonnen met het optimaliseren van bijna alle gebruikte images op zowel de overzicht's als de detailpagina. Na de afbeeldingen ben ik aan de slag gegaan met de `CriticalCSS`.

<hr>

### ✋ Pre optimization

<img width="800" src="https://github.com/boudewijnbout/performance-matters-serverside-optimization/blob/main/public/images/Schermafbeelding%202022-05-04%20om%2013.28.31.png" />

In bovenstaande foto is te zien hoeveel bestanden er in totaal worden ingeladen bij het laden van de pagina, en hoe groot deze zijn qua bytes.
- Grootte in totaal: `342kb`
- Afgerond in: `363ms`

<hr>

## 🤘🏼 Client Side Optimalisaties

### 🏞 Afbeeldingen

Afbeeldingen waarin in de Chippr.dev een grote last in het laden van de pagina, vooral bij langzamere verbindingen was dit te merken. Dit kwam voornamelijk, omdat foto's allemaal png's over jpg's waren en een onnodig grote resolutie hadden. Ik heb dit opgelost door onderstaand patroon in mijn HTML te gebruiken. Deze code kijkt naar welk formaat de browser heeft en levert daar de beste afbeelding bij. Dat is standaard `avif`, als deze niet word ondersteund word `webp` gebruikt en als laatste kan nog `jpg` worden gebruikt. Dit zorgt ervoor dat iedere gebruiker een goede afbeelding te zien krijgt die in `kb` een stuk kleiner is dan de oorspronkelijke afbeelding.

```html
<picture>

  <!-- Avif -->
  <source
    sizes="(max-width: 1024px) 100vw, 1024px"
    srcset="
      images/team-1-1024.avif 1024w,
      images/team-1-975.avif   975w,
      images/team-1-766.avif   766w,
      images/team-1-533.avif   533w
    "
    type="image/avif"
  />

  <!-- WebP -->
  <source
    sizes="(max-width: 1024px) 100vw, 1024px"
    srcset="
      images/team-1-1024.webp 1024w,
      images/team-1-975.webp   975w,
      images/team-1-766.webp   766w,
      images/team-1-533.webp   533w
    "
    type="image/webp"
  />

  <!-- JPG -->
  <source
    sizes="(max-width: 1024px) 100vw, 1024px"
    srcset="
      images/team-1-1024.jpg 1024w,
      images/team-1-975.jpg   975w,
      images/team-1-766.jpg   766w,
      images/team-1-533.jpg   533w
    "
    type="image/jpeg"
  />

  <img src="images/team-1.jpeg" alt="Photo" />
</picture>
```

### 💅🏼 Critical CSS

Nadat ik klaar was met het optimaliseren van de afbeeldingen van de Chippr.dev website ben ik aan de slag gegaan met het toepassen van een methode die heet: `CriticalCSS`. Om dit toe te passen heb ik een node script geschreven die automatisch de CriticalCSS uit andere CSS bestanden haalt en dan zelf in een CSS bestand schrijft. Vervolgens heb ik zelf een CSS bestand aangemaakt waarin alleen de CriticalCSS geplaatst was. Dit CSS bestand liet ik dan via HTML inladen, asynchroon met de HTML DOM structuur. Dit zorgt ervoor dat in het geval van de website van Chippr.dev de CSS van de banner sectie altijd snel word geladen, zodat de gebruiker altijd al iets te zien heeft op zijn/haar scherm.

Hieronder staat de code die ervoor zorg dat het `Critical.css` bestand asynchroon word geladen met de HTML DOM structuur:

```html
 <link rel="preload" href="css/critical.min.css" as="style">
 <link rel="stylesheet" href="css/critical.min.css" media="print" onload="this.media='all'">
```
 
# 🏎 Optimalisatie Eindresultaat

Na het toepassen van alle optimalisaties, zijn onderstaande gegevens de meest up-to-date testen die ik op de Chippr.dev website heb uitgevoerd. Het is hierbij belangrijk om te zeggen dat de testomgeving waarin ik test `local` is, wat betekend dat het op mijn eigen machine word uitgevoerd. Het is daarnaast ook interessant om te noemen dat veel van mijn tests op mijn thuisnetwerk zijn uitgevoerd, maar mijn thuisnetwerk is niet heel sterk in vergelijking met die van school. Dit zorgt voor verschillende test resultaten en verklaart ook waarom de gegeven score's soms ietwat laag lijken.


<img width="800" src="https://github.com/boudewijnbout/performance-matters-chippr.dev/blob/main/assets/Schermafbeelding%202022-05-18%20om%2018.54.16.png" />

In bovenstaande foto is te zien hoeveel bestanden er in totaal worden ingeladen bij het laden van de pagina, en hoe groot deze zijn qua bytes. Deze foto genomen na de clientside en serverside optimalisaties.

- Grootte bestanden in totaal: `399kb`.
- Afgerond in: `190ms`.

<hr>

### 🗼 Lighthouse check

<img width="800" src="https://github.com/boudewijnbout/performance-matters-chippr.dev/blob/main/assets/Schermafbeelding%202022-05-18%20om%2018.53.49.png" />

In bovenstaande foto is de lighthouse check te zien die ik heb gedaan, nadat ik beide clientside en serverside optimalisaties had afgerond. Bij zo goed als alle punten is een duidelijke verbetering te zien in performance.


