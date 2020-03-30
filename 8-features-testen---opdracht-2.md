Deze 8 features heb ik getest in chrome. Andere browsers zal ik in een nieuwe wiki onderzoeken. 

## 1. kleuren 
De kleuren heb ik zo uitgekozen dat het goed in contrast staat met elkaar. Mijn hoofdkleuren zijn zwart en geel. Als achtergrond gebruik ik donkergrijs. Ik gebruik ook paars voor als iets moet opvallen. Zoals een focus of een hover op een element. Ik heb deze kleur paars gekozen omdat deze kleur recht tegenover de kleur geel staat in het kleurenwiel. Hierdoor blijft de contrast hoog. 

Ik gebruik nooit geel op paars of andersom want dan is het moeilijk lezen. Letters maak ik of zwart (als de achtergrond geel is) of wit (als de achtergrond zwart is. Als de knoppen paars worden omdat daar de focus ligt, maak ik de tekst wit voor meer contrast.

Tijdens mijn kleurenblinden test kwamen de kleuren goed naar voren op 1 na. Als je kleurenblind voor blauw bent (Tritanopia) dan word paars moeilijker te zien. De tekst bleef leesbaar en elementen bleven opvallend omdat het gebeurd bij een actie en het vrij groot in beeld is. Alleen dit kan misschien voor een iets mindere ervaring zorgen. 

Hier zou de border om de input en label paars moeten zijn maar het heeft nu een bijna witte kleur. 

![Schermafbeelding 2020-03-30 om 19 46 16](https://user-images.githubusercontent.com/45541885/77944520-68281a00-72bf-11ea-8f04-fd1c505a0b64.png)

## 2. Afbeeldingen uit
In mijn website maak ik eigenlijk bijna geen gebruik van afbeeldingen. Ik heb op het laatst gekozen om nog een feestelijke svg te plaatsen. Dit is gewoon een inline SVG. Voor screenreaders kan ik een SVG ook een titel geven die wordt voorgelezen aan de gebruiker. Dit heb ik gevonden op css tricks. Dit heb ik ook toegepast zodat gebruikers geen content missen. 

SVG een titel geven voor screenreaders: https://css-tricks.com/accessible-svgs/

## 3. Geen muis
Om ervoor te zorgen dat de website ook fijn werkt zonder muis heb ik veel gebruik gemaakt van :focus. Ik wilde dat het duidelijk bleef waar de gebruiker zich bevindt in de website. Dat heb ik gedaan met een paarse kleur op het achtergrond of als border zodat de focus daar blijft. Alle elementen die gefocust moeten worden kunnen dat. Daarvoor heb ik gebruik gemaakt van input velden en a linkjes. Ik heb 1 button in mijn website. Ik las op deze website (http://web-accessibility.carnegiemuseums.org/content/buttons/) dat je het beste buttons kan gebruiken voor als je javascript functions wilt triggeren en voor “klikbare” acties zoals iets downloaden of een link delen.

![Schermafbeelding 2020-03-30 om 18 00 17](https://user-images.githubusercontent.com/45541885/77943843-3793b080-72be-11ea-871e-0d9de9bb06e0.png)

![Schermafbeelding 2020-03-30 om 18 00 22](https://user-images.githubusercontent.com/45541885/77943854-39f60a80-72be-11ea-8e82-264fcd2dffbf.png)

![Schermafbeelding 2020-03-30 om 17 59 52](https://user-images.githubusercontent.com/45541885/77943864-3d899180-72be-11ea-9524-e67d1d91b512.png)

![Schermafbeelding 2020-03-30 om 19 43 18](https://user-images.githubusercontent.com/45541885/77944189-c86a8c00-72be-11ea-813d-1e8a988ebdf2.png)

## 4. Custom fonts
In mijn website heb ik gebruik gemaakt van web safe fonts. Dus als het goed is ervaart een gebruiker geen problemen met het font. Daarnaast heb ik ook nog 2 fallbacks voor als het font niet kan laden. 
```
body {
    background-color: var(--dGrijs);
    font-family: Arial, Helvetica, sans-serif;
}
```

## 5. Langzaam internet
Als een gebruiker langzaam internet heeft doet de website het nog wel alleen natuurlijk langzamer. Een vervelende ervaring die een gebruiker kan hebben is dat het laden van een volgende pagina langer kan duren en dat ik in de tussentijd geen feedback geef. De knop waar de gebruiker op klikte blijft wel paars zodat je wel weet dat je hebt geklikt. Maar je wilt natuurlijk wel meer feedback dan dat. Dit heb ik dan ook bij mijn to do lijstje gezet voor als ik meer tijd had voor dit project. 

Als een gebruiker geen internet heeft krijgt diegene een offline bericht te zien. Ik wil daar graag nog een mooie pagina van maken in de stijl van de website zodat het samenvalt. 

![Schermafbeelding 2020-03-30 om 18 45 17](https://user-images.githubusercontent.com/45541885/77944229-e0daa680-72be-11ea-8cdd-176c497b73e7.png)

## 6. Geen javascript
Zonder javascript blijft de core functionaliteit het doen. De gebruiker kan van de ene naar de andere pagina en via de server worden de antwoorden opgeslagen in de url. 

De animaties tussen pagina’s doen het bij mij ook nog steeds als ik javascript uitzet. Dat geldt hetzelfde voor de button die de url opslaat. 

## 7. Local storage en cookies uit
Op de website maak ik geen gebruik van local storage en cookies. Als ik de cookies dan ook uit zet merk ik geen verschil. 
