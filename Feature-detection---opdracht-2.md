## HTML 
### SVG
Wat mij opviel is dat svg niet overal ondersteund werd. In IE 6 en 7 en op Android browsers van 2.3 en lager heeft het geen ondersteuning. Daarom heb ik er toch voor gekozen om het als een image te laden. Ik probeerde fallbacks te zoeken voor svg elementen alleen die fallbacks waren alleen voor als de svg interactief was en dat is in mijn geval niet zo. 

Daarom kan ik beter een img tag gebruiken want die wordt in elke browser ondersteunt. Het effect blijft hetzelfde en de screen reader kan het makkelijk lezen. 
- SVG browser ondersteuning https://caniuse.com/#search=svg

### Type=”tel” en type=”email”
Deze twee types worden op veel oude browsers niet ondersteund. Ik heb besloten om in plaats van de types, patterns te gebruiken en als type text te gebruiken. Voor de telefoon input was dat iets simpeler. Je kan zeggen dat de input values nummers moeten worden en de pattern is makkelijk te begrijpen. 

Ik ben er vanuit gegaan dat mensen die de enquete invullen een Nederlands telefoonnummer hebben. Ik heb deze keuze gemaakt omdat de enquête zelf in het Nederlands is en de doelgroep zijn de studenten van deze minor en die komen uit Nederland. 

```
<input type="text" id="telnmr" name="q3" inputmode="numeric" placeholder="06-1234678" pattern="[0-9]{2}[-][0-9]{8}" value="<%= queries.q3 %>">
```
Voor e-mail zit het iets ingewikkelder, ze zijn veel onvoorspelbaarder. E-mail adressen kunnen veel verschillende tekens bevatten en daarnaast is wat er achter de punt staat ook altijd weer anders. Ik heb wel onderzoek gedaan naar patterns alleen kreeg veel verschillende patterns naar voren en wist niet goed welke nu het beste is. Ik kwam 1 goede website tegen die ook aangaf dat bijna elke pattern wel weer een minpunt heeft. Ik heb daarom gesloten dit veld open te laten.

Deze pattern kwam voor mij het beste naar voren. Ik heb hier niet mee getest en zou dat graag nog wel willen doen voordat ik deze pattern in mijn code implementeer. 
```
\A(?=[a-z0-9@.!#$%&'*+/=?^_‘{|}~-]{6,254}\z)
 (?=[a-z0-9.!#$%&'*+/=?^_‘{|}~-]{1,64}@)
 [a-z0-9!#$%&'*+/=?^_‘{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_‘{|}~-]+)*
@ (?:(?=[a-z0-9-]{1,63}\.)[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+
  (?=[a-z0-9-]{1,63}\z)[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\
```

- Type tel en email browser ondersteuning https://caniuse.com/#search=type%3Dtel
- Telefoon pattern voor html https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/tel
- Pattern voor email https://www.regular-expressions.info/email.html


## CSS
### :root
:root word ook niet in elke browser ondersteunt (Android browser 4.4.4 en lager, Opera Mobile 12.1 en lager en IE 8 en lager). Ik heb heel veel gebruik gemaakt van de :root en daar heb ik nu ook fallbacks voor. Dat heb ik op deze manier gedaan: 
```
main > p > a {
   color: #f9d71c;
   color: var(--geel);
}
```

In principe kan de :root nu helemaal weggelaten worden alleen voor jezelf (en als je in een team werkt) is een style guide toch wel handig. Je moet dan alleen wel onthouden dat je fallbacks ervoor schrijft. Je zou ook eventueel eerst alles met de :root doen en vervolgens deze vervangen voor “harde” waardes zoals een hex code. 

- :root browser ondersteuning https://caniuse.com/#search=%3Aroot
- Fallback voor :root https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties

### CSS3 selectors
Veel selectors die ik heb gebruikt worden niet ondersteunt door ontzettend veel browsers. Ik maakt bijvoorbeeld gebruik van dit soort selectors:
```
input[type=submit]:focus {
   border-style: none;
   background-color: #b71cf9;
   background-color: var(--paars);
   color: var(--wit);
}
```

Helaas kan ik dit handige trucje niet gebruiken en dus maak ik classes aan want die worden wel ondersteunt op elke browser. 

Dan maar op deze manier: 
```
.typeSubmit:focus {
    border-style: none;
    background-color: #b71cf9;
    background-color: var(--paars);
    color: #fff;
    color: var(--wit);
}
```
- CSS3 selectors browser ondersteuning https://caniuse.com/#search=CSS3%20selectors
- Classes in css browser ondersteuning https://caniuse.com/#search=class%20css

### Border radius
De border radius wordt niet op alle browsers ondersteund. Ik zocht naar fallbacks voor dit probleem en kwam veel libraries tegen die het oplossen. Ik kwam ook een aantal webkit oplossingen tegen. Geen van beide is ideaal en ook niet volgens de opdracht. Ik heb overwogen dit probleem zo te laten. De border radius is een stijl en kan ook zonder ronde hoeken werken. Het ziet er misschien dan niet helemaal uit zoals ik het wil maar de functionaliteit gaat niet verloren. 

- Border radius browser ondersteuning https://caniuse.com/#search=border%20radius
- Libraries voor border radius fallbacks https://stackoverflow.com/questions/4112854/implementing-rounded-corners-with-ie-fallback
- Webkits voor border radius fallbacks https://css-tricks.com/quickie-css3-tricks-with-fallbacks/

### Box shadow
De box shadow heeft hetzelfde probleem als de border radius. Het wordt op een aantal browsers niet ondersteunt (IE 8 en lager, Fixefox 3 en lager, Opera 10.1 en 10.2 en op alle Opera Mini’s) De enige oplossing die ik eigenlijk tegen kwam voor een fallback waren webkits. Dat is niet volgens de opdracht dus ik heb het zo gelaten. 

- Box shadow browser ondersteuning https://caniuse.com/#search=box%20shadow
- Webkits voor box shadows https://css-tricks.com/snippets/css/css-box-shadow/

#### Met border radius
![Schermafbeelding 2020-03-30 om 20 57 20](https://user-images.githubusercontent.com/45541885/78020257-6d35a980-7351-11ea-8c9b-79b4aca5949c.png)

#### Zonder border radius
![Schermafbeelding 2020-03-31 om 10 22 23](https://user-images.githubusercontent.com/45541885/78020265-6f980380-7351-11ea-8087-4f48fb59c7fe.png)

### :focus-within
Het verbaast me dat focus-within op de helft van de browsers niet ondersteunt wordt. Ik heb gezocht naar oplossingen alleen omdat het een pseudo class is, is het moeilijk te checken of de browser het ondersteunt. 

Daarom heb ik besloten geen gebruik te maken van focus-within. Jammer want de focus werd wel groter en duidelijker. Nu heb ik de focus op de input en textarea’s gezet. Het blijft zichtbaar maar minder dan voorheen. Nu ziet de focus er zo uit: 


![Schermafbeelding 2020-03-31 om 11 29 21](https://user-images.githubusercontent.com/45541885/78020332-91918600-7351-11ea-8ad8-ec3fa62dbdbc.png)

![Schermafbeelding 2020-03-31 om 11 29 30](https://user-images.githubusercontent.com/45541885/78020336-93f3e000-7351-11ea-8b4f-1cf35814b891.png)

![Schermafbeelding 2020-03-31 om 11 30 49](https://user-images.githubusercontent.com/45541885/78020452-c7366f00-7351-11ea-9b16-1e70be1ccf7a.png)

In plaats van zo: 

![Schermafbeelding 2020-03-30 om 20 57 09](https://user-images.githubusercontent.com/45541885/78020359-9f470b80-7351-11ea-9f0b-6440ad22830c.png)

![Schermafbeelding 2020-03-30 om 18 00 22](https://user-images.githubusercontent.com/45541885/78020364-a2da9280-7351-11ea-91ed-615de943d4e3.png)

![Schermafbeelding 2020-03-31 om 13 15 26](https://user-images.githubusercontent.com/45541885/78020406-b554cc00-7351-11ea-9856-556ca5cb3b07.png)

- :focus-within browser ondersteuning https://caniuse.com/#search=focus-within

### Transform
Transform wordt in een aantal browser niet ondersteund  (IE 8 en lager, Fixefox 3 en lager, Opera 10.1 en 10.2 en op alle Opera Mini’s). Ik maak hiervoor twee dingen gebruik van. Voor de animatie tussen de pagina’s door en voor de klik animatie op buttons. Voor de animaties tussen de pagina’s is het geen probleem maar ik gebruik transform wel echt als feedback voor als een gebruiker op de knop klikt en als dat niet gezien wordt omdat de browser dat niet ondersteunt geeft dit geen goede ervaring. 

Daarom heb ik besloten om ook als feedback mee te geven dat de achtergrond van de knop donker wordt als de gebruiker klikt. Mocht de animatie niet werken geeft de knop nog wel feedback. 

- Transform browser ondersteuning https://caniuse.com/#search=transform

Ik kon geen screenshot maken van mijn oplossing dus zou je het zelf even moeten testen in mijn website. 

### Animaties 
Animation-name, animation-duration, animation-fill-mode en keyframes worden op hele oude browsers niet ondersteunt deze properties gebruik ik alleen voor de animatie tussen de pagina’s door en zonder deze animatie kan de gebruiker gewoon doorgaan met het invullen van het formulier. De meeste websites maken geen gebruik van dit soort animaties waardoor de gebruiker het ook niet zal missen als diegene het dan ook niet te zien krijgt. Dit is een mooie enhancement voor als de gebruiker een moderne browser gebruikt. 

Ik heb er daarom voor gekozen om deze feature in een @supports te zetten: 
```
@supports (animation-duration: 1500ms){
    .show {
        animation-name: open;
        animation-duration: 1500ms;
        animation-fill-mode: forwards;
    }
    
    .hide {
        animation-name: close;
        animation-duration: 1500ms;
        animation-fill-mode: forwards;
    }
}
```
Nu kan het veilig getoond worden als deze feature word ondersteunt door de browser. Ik heb gekozen om te kijken naar de animation-duration omdat deze in 1 extra browser niet werd ondersteunt. 

- Animation-name browser ondersteuning https://caniuse.com/#search=Animation-name
- Animation-duration browser ondersteuning https://caniuse.com/#search=animation-duration
- Animation-fill-mode browser ondersteuning https://caniuse.com/#search=animation-fill-mode
- Keyframes browser ondersteuning https://caniuse.com/#search=keyframes

### em (en rem) 
Op een aantal browsers wordt em en rem niet ondersteund als fallback geef ik ook de waardes mee in pixels zodat de elementen ook goed komen te staan in de browsers waarin em en rem niet ondersteunt wordt.

```
fieldset {
   border-style: dashed;
   border-color: #f9d71c;
   border-color: var(--geel);
   border-width: 5px;
   padding: 48px 0em 48px 32px;
   padding: 3em 0em 3em 2em;
   background-color: #000;
   background-color: var(--zwart);
}
``` 

- em browser ondersteuning https://caniuse.com/#search=em%20unit

## Javascript 
### getElementByClassName
getElementByClassName wordt niet op elke browser ondersteunt (alleen IE 8 of lager en firefox 2 niet). Ik maak hier gebruik van om de animatie te starten als je naar een andere pagina gaat. Ik vind dat een mooie enhancement dus ik ga hier geen fallback voor maken. 

Als je dat wel zou willen wordt er aangeraden om dat in jquery en een framework te doen. Dat werkt het beste. Maar je kan het ook in javascript oplossen. Op stack overflow staat een aantal handige oplossingen voor als je hier wel een fallback voor wilt hebben. 

- getElementByClassName browser ondersteuning https://caniuse.com/#search=getelementsbyclassname
- Stack overflow getElementByClassName fallback https://stackoverflow.com/questions/1818865/do-we-have-getelementsbyclassname-in-javascript

### Execcommand 
Dit gebruik ik om ervoor te zorgen dat gebruikers met een knop de url kunnen kopieren. Het wordt op veel browsers ondersteunt behalve Firefox 8 of lager, Safari 4.1 of lager, alle Opera mini’s en Android browser 4 of lager. Voor deze browsers heb ik niet echt een fallback geschreven maar een functie dat als het niet ondersteunt wordt dat de copy knop niet beschikbaar is. Op deze manier missen gebruikers de enhancement feature niet maar staat er wel in de tekst dat ze de url kunnen kopieren. 
```
if (document.execCommand('copy') == false) {
    document.getElementById("urllink").style.display = "none";
    document.getElementById("buttonClickUrl").style.display = "none";
}
```

- Execcommand browser ondersteuning https://caniuse.com/#search=Execcommand
- “Fallback” voor execcommand https://stackoverflow.com/questions/36153898/how-to-detect-copy-to-clipboard-functionality-before-using-it