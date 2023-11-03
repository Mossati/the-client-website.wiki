# Accessibility
Voor mijn website heb ik de toegankelijkheidstest toegepast om inzicht te krijgen
in de score van mijn website en welke aanpassingen ik zou moeten doen.

## Lighthouse Test
De score was 78 en het probleem zat in de buttons en a elementen die de juiste benaming 
misten.
Ik heb vervolgens mijn buttons en a elementen aangepast door ze een aria-label te geven die
aangeeft wat de button doet en waarvoor hij staat.

De element met het probleem was de "Rain-Mode" button die ik heb toegevoegd die een soort
van dark-mode toepast op mijn pagina waardoor de navbar en footer donkerder worden om een regen wolk
te immiteren.
Voor deze button heb ik de aria-label "dark-mode" gebruikt om het voor screenreaders duidelijk te maken wat de buttons precies doet.

```html
   <h1>B-RAIN<span><button aria-label="dark-mode" id="dark-mode" class="btn-rain"><i class="fa-solid fa-droplet"></i></button></span></h1>
```

De andere a element was een icoon voor linkedin die geen tekst bevat omdat het alleen een icoon is,
deze element heb ik de aria-label "Linkedin" gegeven zodat je met de screenreader makkelijk kan zien waar de element
naar linkt.

```html
   <li><a href="https://www.linkedin.com/company/spatwater/" aria-label="linkedin"><i class="fa-brands fa-linkedin"></i></a></li>
```

Na deze aanpassingen is de score gestegen naar 95.
![image](https://github.com/Mossati/the-client-website/assets/47789542/26124490-0acb-4765-959c-3ce8a349a527)

De website heeft alleen een probleem met de kleur contrast maar dat komt doordat ik de kleuren gebruik van
SPATwater die niet zo'n goede contrast hebben, maar ik heb het niet aangepast omdat ik wil dat mijn website
hetzelfde kleurstijl heeft als SPATwater zodat het bij elkaar past.
De kleuren kunnen makkelijk worden aangepast om de contrast te verbeteren als de opdrachtgever dat zou aangeven.


