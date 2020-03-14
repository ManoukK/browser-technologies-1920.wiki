# 1. Kleuren 
Voor deze test heb ik de plugin van Chrome gedownload: colorblinding

Als je kleurenblind bent voor groen (dat heet deuteranopia) dan is mijn website niet ideaal. De kleuren worden geel-ish en valt weg op de achtergrond. Het contract word een stuk lager en de elementen worden lastiger te onderscheiden van het achtergrond. Dat probleem zie je vooral hier. 
 
![Schermafbeelding 2020-03-12 om 16 03 26](https://user-images.githubusercontent.com/45541885/76535375-0bcd9980-647b-11ea-8fce-b6dcbf3feaa0.png)

Als je voor blauw kleurenblind bent (dat heet tritanopia) dan zijn deze twee knoppen moeilijk te onderscheiden. In principe is dat niet heel erg want er staan ook teksten in de knoppen.
 
![Schermafbeelding 2020-03-12 om 16 01 42](https://user-images.githubusercontent.com/45541885/76535315-f5274280-647a-11ea-9528-b5db747843cd.png)

In de andere settings zag alles er duidelijk uit. Ook in grijs tinten. 

### Hoe kan ik dit verbeteren?
Ik moet de kleuren eerst testen op kleurenblind voordat ik het kleurenpalet ga gebruiken. Ook tussendoor blijven testen op contrast. 

# 2. Afbeeldingen uit
Voor de meeste afbeeldingen krijg ik de alt tekst te zien. Alleen voor de boeken zelf niet. De titel en verdere informatie is wel beschikbaar dus misschien is een alt tekst voor de boeken niet heel erg nodig. Ik had wel een algemene alt tekst voor de boeken kunnen maken. 

Een probleem die ik wel heb is dat de knop van het formulier nu niet meer beschikbaar is. Hier had ik wel wat voor moeten oplossen. 

![Schermafbeelding 2020-03-12 om 16 19 16](https://user-images.githubusercontent.com/45541885/76536929-4d5f4400-647d-11ea-9bf9-9ab91ab472d1.png)

De boeken afbeeldingen zijn nu ook veel kleiner waardoor de content "verspringt". Dit is niet heel storend alleen dat kan het wel zijn. 

![Schermafbeelding 2020-03-12 om 16 19 37](https://user-images.githubusercontent.com/45541885/76536958-55b77f00-647d-11ea-9ef0-d36ef44b3791.png)

### Hoe kan ik dit verbeteren?
De volgende keer moet ik een width en een height meegeven aan mijn afbeeldingen zodat deze geen "popcorn" effect geven. 

Ik moet er opletten dat knoppen, iconen en andere dingen die van belang zijn ook beschikbaar zijn zonder plaatjes. Ook voor blinden is dat heel handig. Eigenlijk moet ik bij alles een tekstje neerzetten. 

# 3. Geen muis 
Zonder muis navigeren is op deze website best irritant. Ik heb op een aantal plekken de focus uitgeschakeld waardoor je een beetje verdwaald raken in de site. 

Zo heb ik de focus van het vragenstel-input weggehaald. Je kan er wel nog in typen maar het valt niet op dat je daar bent. Ook de enter knop ernaar heeft helemaal geen focus. Dit had wel gemoeten ook al kan je typen en dan op enter drukken. 

![Schermafbeelding 2020-03-12 om 16 22 48](https://user-images.githubusercontent.com/45541885/76537421-0887dd00-647e-11ea-99f0-36d4e958e138.png)

Ook de knop om boeken te verwijderen heeft helemaal geen focus. Je kan er zelfs niet bij met het toetsenbord terwijl dit wel een belangrijke interactie is op de website. De knop ernaast heeft dan wel weer een mooie focus. 

![Schermafbeelding 2020-03-12 om 16 22 14](https://user-images.githubusercontent.com/45541885/76537549-3705b800-647e-11ea-8d1d-1d3a8d8605f0.png)

Wat nog het belangrijkste is, is dat de gebruiker zonder toetsenbord helemaal geen boeken kan zoeken. Als je op de website komt moet je eigenlijk als eerste kiezen of je al een onderwerp hebt of niet. Daar is de hele site en content op gebaseerd. Nu kom je met je toetsenbord nooit bij de ja en nee buttons wat helemaal niet handig is! Deze knoppen worden gewoon overgeslagen. De print button heeft hetzelfde probleem. 

![Schermafbeelding 2020-03-12 om 16 24 46](https://user-images.githubusercontent.com/45541885/76537777-906de700-647e-11ea-80e0-e0ec0ad00bc2.png)

### Hoe kan ik dit verbeteren?
Voor de textfield kan ik de focus stylen in css of gewoon helemaal niet weghalen. 

Ik moet geen labels gebruiken en die als button stylen. Labels zijn niet focusable en kan je er dus met het toetsenbord er ook niet bij. Je zou dit op kunnen lossen met tabindex alleen dit is niet het beste manier. Je kan misschien (ik weet niet of dat heel semantisch is) de labels vervangen voor buttons of a-linkjes. Maar je kan ook de inputs zo stylen dat het buttons worden (zoals met checkboxes en radio buttons) 

# 4. Custom fonts 
De fonts heeft voor mij niet veel problemen. Ik heb namelijk 2 fallbacks en ik gebruik een websafe font, Ariel. Dit zorgt ervoor dat het niet veel schade veroorzaakt als een font niet kan inladen. 

![Schermafbeelding 2020-03-12 om 16 37 17](https://user-images.githubusercontent.com/45541885/76538694-fe66de00-647f-11ea-8cc0-ebde1d787daa.png)

### Hoe kan ik dit verbeteren?
Zo door blijven gaan. Mocht ik andere fonts willen gebruiken moet ik voordat zo die fallbacks neer blijven zetten.

# 5. Langzaam internet
Mijn website lijkt niet veel problemen te hebben als ik het netwerk op slow 3G zet. De api is wat langzamer en het laden van de detail pagina is niet super snel maar het wachten is niet heel lang. Dat verbaast me wel want ik had verwacht dat de api veel langzamer zou worden. Je hebt wel dat alles verspringt zodra het inlaad. Dat is wel een irritante ervaring. 

### Hoe kan ik dit verbeteren?
Ik kan gebruik maken van een skeleton ui en een laadscherm/icoon. Dat helpt al een stuk met de ervaring van de website. Zo zorg je er ook voor dat je geen popcorn effect krijgt en dat de gebruiker een beetje weet wat hij/zij kan verwachten. 

# 6. Geen javascript
Zonder javascript mist er veel content die ook zonder javascript ingeladen kan worden. Dat is heel zonde. Voor de rest doet de api het niet meer maar dat "mag" want dat is logisch. Het is alleen zo zonde dat de gebruiker nu ook de titel niet meer kan zien en het kopje over bronvermelding niet meer kan lezen. Dat moet zonder javascript ook te zien zijn. 

Hier zie je ook dat de titel weg is. 

![Schermafbeelding 2020-03-12 om 16 47 47](https://user-images.githubusercontent.com/45541885/76539595-43d7db00-6481-11ea-990c-5af3fb70a680.png)

Ik kom er nu ook achter dat de gebruiker zonder javascript ook helemaal geen onderwerp kan invullen/kiezen. Hier twijfel ik nog over of het echt nodig is om dit zonder javascript te laten werken. Als het werkt zonder javascript heeft de gebruiker er als nog niks aan want de api doet er voor de rest niet. Maar het is wel vervelend dat je "nooit" zal weten wat er achter die knoppen zit. (Dan zou je de hele vraag weg moeten laten)

![Schermafbeelding 2020-03-12 om 16 47 59](https://user-images.githubusercontent.com/45541885/76539798-87cae000-6481-11ea-9cf8-71345b884ad3.png)

### Hoe kan ik dit verbeteren?
De meeste en belangrijkste content moet gewoon in html (en css) komen te staan. Als iemand niet op een knop kan klikken omdat het javascript triggert dan zou eigenlijk die hele knop weg moeten, vind ik zelf, tenzij het heel belangrijk is. 

Ik kan met noscript in html ervoor zorgen dat iemand de website krijgt zonder javascript maar wel met alle belangrijke elementen. Op deze manier kan je ook dingen toevoegen, weglaten en anders stijlen. Dit maakt de ervaring voor een gebruiker een stuk aangenamer en de gebruiker heeft het hoogst waarschijnlijk niet door. 

# 7. Local storage en cookies uit
Als ik deze twee uitzet krijgen we precies hetzelfde probleem als dat javascript uit staat. Ik maak wel gebruik van local storage dus stel ik kon dat apart uitzetten dan zou iemand geen gebruik kunnen maken van de zoekfunctie. 

### Hoe kan ik dit verbeteren?
Eigenlijk niet zo veel. Behalve de punten toepassen die ik onder "geen javascript" heb beschreven. 

# Als ik meer tijd en budget had voor dit project 
Een todo lijstje met alle punten die ik hierboven heb behandeld voor als ik meer tijd en budget had. 

- [ ] Andere kleurenpalet gebruiken. Een kleurenpalet waarbij elke kleur een goed contrast heeft en past met elk soort kleurenblind type. 
- [ ] Alt teksten zetten op afbeeldingen. Ook als deze in javascript worden gerenderd. 
- [ ] Geen knoppen gebruiken met alleen maar een afbeelding.
- [ ] Een width en een height aan afbeeldingen geven om popcorn effecten te voorkomen. 
- [ ] Focus niet in css weghalen en kiezen of ik de default styling ga gebruiken of een eigen styling voor gefocuste elementen ga maken. 
- [ ] Geen labels gebruiken als buttons. Deze een tabindex meegeven (liever niet) of gebruik maken van het input die erbij hoort. Als beide niet kunnen moet ik kijken of ik gebruik kan maken van buttons of a-linkjes. 
- [ ] Tijdens het laden van de website/api een skeleton UI laten zien. Als dat niet lukt kan ik gebruik maken van een laad icoontje. 
- [ ] Belangrijkste content laten zien ook als javascript uit staat. Er zit nog het een en ander in javascript wat ook in html kan staan. 
- [ ] Gebruik maken van noscript als iemand geen javascript heeft en dan een tweede pagina laten zien die wel de tips en tricks laat zien maar geen boeken. 
