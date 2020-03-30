> Link naar het artikel: https://daverupert.com/2020/02/html-the-inaccessible-parts/

Door niet alleen maar div’s en span’s te gebruiken creëer je een grote toegankelijks impact. 

```
<input type=”number”>
```
- Kan niet herkend of geselecteerd worden als je gebruik maakt van Dragon Naturally speaking. 
- Is unlabeled in de NVDA elementen lijst (NVDA = screen reader) 
- Word een spin button in de NVDA’s object navigation. Bevat een edt ved en 2 buttons erin. 
- Word gereport als unlabeled edit velden als de NVDA + tab gebruikt. 


```
<input type=”date”>
```
- Je kan dit niet gebruiken met Dragon Naturally speaking.
- Sommige browsers gebruiken als foutmelding yyyy-mm-dd en niet de datum logica van de locatie van de gebruiker.
- Om vorige geselecteerde datums te horen op Android moet diegene helemaal naar kalender.
- Invalid datums zijn visueel wel te zien maar vaak niet te horen.
- In IE11 en safari op mac worden velden gezien als tekst velden en default datums worden op een vriendelijke manier getoond.


```
<Input type="search">
```
- Het heeft geen voordelen. Je kan beter type text gebruiken.
- Als je daarnaast ook een zoek knop maakt met search heb je deze type niet nodig.
- Je kan ook role=search gebruiken in plaats van type.
- Er is geen speciale command die naar search gaat.


```
<Select multiple>
```
- Hele lage succes rate en lage usability score.
- Via toetsenbord of voice is het bijna onmogelijk om iets te selecteren en verder te gaan.


```
<Progress>
```
- Screen readers hebben moeite met het voorlezen van dit soort elementen.
- Een gestijlde progress bar is niet volledig toegankelijk voor alle browsers en screen readers 
- Hide de progress bar voor screen readers en hide de tekst visueel die erbij hoort


```
<Meter>
```
- Door de meter te stijlen heeft dat effect op hoe een screen reader het leest.
- Internet Explorer 11 support dit niet.
- Zelfs ongestijld heeft de screen reader in nieuwe browsers er problemen mee. 


``` 
<dialog> 
```
- Als je uit de dialoog wilt word je snel gedesoriënteerd. 
- In VoiceOver word je teruggestuurd naar de root van de pagina. 
- De polyfills zorgen voor veel problemen. 


```
<details> <summary>
```
- Summary heeft als rol:button.
- Buttons boven de h1 zorgt ervoor dat de screenreader er niet bij kan. 


```
<video>
```
- Native video players zijn consistent in hun keyboard en screen reader support. 
- Firefox heeft de slechtste gebruikers ervaring wat betreft video element in html. 
- Je kan het beste plyr gebruiken voor video’s


```
<div onclick> 
```
- Pijltje naar beneden op de keyboard word gezien als een klik terwijl je dat misschien helemaal niet wilt. 


```
<div aria-label>
```
- Aria-labels, aria-labelledby en aria-describedby werkt niet op alle html elementen. 
- Aria-label en labelledby geeft elementen een accessible naam. 
- Aria-describedby geeft elementen een accessible beschrijving. 
- Deze aria’s werken alleen maar met deze elementen: audio, video, input, href, select, button, textarea, header, footer, main, nav, aside, section, form, role, progressbar, tooltip, slider, dialog, iframe, img


```
< a href> <div> block links </div> </a>
```
- Stop niet alles in een link zoals het voorbeeld in de titel. 


```
aria-controls
```
- Alleen jaws screen readers support aria’s
- Aria-controls zijn inconsistent.
- Met :focus wil je niet als gebruiker dat je ineens verspringt op de website. 


```
role=”tablist”
```
- Gebruik geen role=”tablist”


> The best approach to fixing most interaction problems is to start out by solving as much as you can via plain old html and javascript. - Jeff Smith
