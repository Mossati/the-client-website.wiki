# Bouwen
Voor deze opdracht hebben we de taak gekregen om 1 pagina te maken die alles verteld over wat en waar b-Rain voor staat.
De pagina moet laten zien hoe het process met regen water werkt en vertellen over de b-Rain app.

### Navbar
Ik heb een nav element aangemaakt met een ul element en een lijst van li elementen.
Er is ook een section element in verwerkt die de logo van SPATwater heeft en de responsive button, deze worden samen naast elkaar gebruikt door
display flex waardoor ze op mobiel en/of tablet op 1 regel komen zonder de button te positioneren met position absolute.
elke li item heeft een href met een id erin zodat wanneer je erop klikt er wordt gescrolled naar de articles met die ids.

```html
<nav>
            <section class="nav-heading">
                <a href="#" class="nav-brand"><img src="./assets/logo_spatwater.png" width="100%" height="100%" alt="logo"></a>
                <div class="nav-toggle" onclick="classToggle(this)">
                    <div class="bar1"></div>
                    <div class="bar2"></div>
                    <div class="bar3"></div>
                </div>
            </section>

            <ul class="nav-items" id="nav-items">
                <li class="nav-link"><a href="#probleem">Waarom het probleem?</a></li>
                <li class="nav-link"><a href="#waarom">Waarom b-rain?</a></li>
                <li class="nav-link"><a href="#contact" class="nav-btn btn-colored"><i class="fa-solid fa-people-pulling"></i> Hoe doe je mee?</a></li>
            </ul>
        </nav>
```

### Bewegende afbeelding
Ik heb een section aangemaakt die ik heb gebruikt voor de navbar en de footer deze section heeft een background image die beweegt
van links naar rechts in een oneindige loop zodat de navbar en footer eruit zien als bewegende wolken.
De animatie is gemaakt door hulp met keyframes waarin ik de background position aan pas.

```html
<section class="moving-cloud"></section>
```
```css
@keyframes scrollCloud {
    from {background-position: 0 0;}
    to {background-position: -100% 0;}
  }
```

### Paragraphs
Voor elke stuk tekst waar veel content in zit heb ik een deel weggehouden achter een button"Lees verder", wanneer je op deze button
klikt komt de rest van de tekst tevoorschijn door een functie te runnen vanuit javascript die de tekst zichtbaar maakt, dit is zodat lezen en scrollen wat makkelijker worden en de pagina ziet er wat overzichtelijker uit.
De span element met de "dots" id laat wat punten zien achter de tekst om aan te geven dat er nog meer tekst is, de span element met
id "section-more" is de tekst die niet zichtbaar is voordat je om de button klikt.

```html
<article id="intro">
            <h2 class="intro-title">Welkom bij b-RAIN, de toekomst van ons water</h2>
            <p>Klimaatverandering zorgt voor meer droogte en wateroverlast door intense buien
                Ons riool kan al dat water bij een bui vaak niet aan, en zorgt voor wateroverlast en vervuild rioolwater
                in ons toch al kwetsbare oppervlaktewater
                Het is tijd om massaal ons regenwater vast te houden en her te gebruiken.
                <span id="dots1">...</span><span id="section-more1">
                Nederland heeft ongeveer 15 miljoen regenpijpen.
                Als je een (kleine) regenton installeert van 100 liter, en je leegt een volle ton tien keer in een jaar
                in je tuin of op je bedrijventerrein...
                Dan ontlasten we ons riool met 1.5 miljard liter water per jaar
                Maar hoe zorg je ervoor dat dit gebeurt zonder dat je zelf elke keer de kraan van je regenwateropslag
                open hoeft te zetten?
                Het is tijd om slim met ons water om te gaan: be b-RAIN!</span></p>
                <button onclick="readArticle1()" class="btn btn-read" id="btn-read1"><i class="fa-brands fa-readme"></i> lees verder</button>
        </article>
```

```javascript
function readArticle1() {
  var dots = document.getElementById("dots1");
  var moreText = document.getElementById("section-more1");
  var btnText = document.getElementById("btn-read1");
  
  if (dots.style.display === "none") {
    dots.style.display = "inline";
    btnText.innerHTML = '<i class="fa-brands fa-readme"></i> Lees verder';
    moreText.style.display = "none";
  } else {
    dots.style.display = "none";
    btnText.innerHTML = '<i class="fa-brands fa-readme"></i> Lees minder';
    moreText.style.display = "inline";
  }
}
```

### Contact formulier
Ik heb een form gebruikt met inputs en labels die je kan invullen.
De h3 tekst geeft aan dat wanneer je de form invult een mail wordt verstuurd met de informatie die je hebt aangegeven.

```html
<article id="contact">
            <h2 class="section-title">Contact</h2>
            <h3 class="contact-title">Kom met ons in gesprek!</h3>
            <h3 class="contact-subtitle">Stuur ons een mail</h3>
            <section class="section-row">
                <div class="col">
                    <form>
                        <label for="name">Naam</label>
                        <input type="text" placeholder="naam...">
                        <label for="email">Email</label>
                        <input type="email" placeholder="email...">
                        <label for="message">Bericht</label>
                        <textarea placeholder="bericht..."></textarea>
                        <input type="submit" class="btn btn-colored">
                    </form>
                </div>
                <div class="col">
                    <img src="./assets/mail.svg" alt="mail">
                </div>
            </section>
        </article>
```

## Code Conventies
* Inspringen in met 1 Tab
* Font size in EM
* [Kebab case voor classes en IDs](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/HTML#class_and_id_names)
* [Classes en ID's in kleine letters](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/HTML#case)
* [Property Name Stops](https://google.github.io/styleguide/htmlcssguide.html#Property_Name_Stops)