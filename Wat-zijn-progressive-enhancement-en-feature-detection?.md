## Wat is feature detection en hoe pas je het toe?
Feature detection betekent dat je op zoek gaat naar features in jouw code die een probleem kunnen veroorzaken in (oude) browsers omdat deze features (nog) niet worden ondersteunt. 

Je kan op verschillende manier feature detections toepassen in jouw code. 

### @support
Via css kan dat bijvoorbeeld met @support() of @support not(). Er wordt dan gekeken of de browser iets ondersteunt en als dat zo is wordt de styling toegepast. Je kan bijvoorbeeld een mooie grid layout maken, kijken of dit ondersteunt wordt en als dat niet zo is een float (of flex) layout laten zien. Op deze manier merkt de gebruiker niet dat hij iets mist. 

De @ support() werkt alleen met properties. Je kan bijvoorbeeld hiermee niet checken of :focus-within werkt en als dat zo is iets laten tonen. 

### Dubbele css regels
Wat je ook kan doen als fallback, zijn dubbele css regels schrijven. Bijvoorbeeld 1 voor em waardes en de ander voor pixels. Of een background met een gradiënt en een background met een hex kleur als fallback. Zo heb je iets meer controle op wat de gebruiker te zien krijgt. Je kan ook overwegen om bijvoorbeeld wel alleen maar in pixels te werken of helemaal geen :root te gebruiken. Maar dit soort keuzes kan je of wil je niet altijd maken en dus kan je best een aantal regels css erbij toevoegen. 

### <noscript> tag
deze oplossing kan je voor zowel javascript als css toepassen. Dit is niet een super goede oplossing want het liefst wil je in je css en javascript al oplossingen hebben voor feature problemen. Maar het is een mogelijkheid om dit toe te passen. 

### Javascript function feature detection
In javascript kan je ook checken of iets ondersteunt wordt of niet. De browser zal een true of false value teruggeven en met deze informatie kan je weer iets mee doen. 

Je kan bijvoorbeeld iets op display none zetten als het niet ondersteunt wordt. Als het niet ondersteunt wordt en de feature is een enhancement raakt gebruiker alleen maar in de war als het voor diegene niet werkt maar het er wel staat. Je hoeft de feature niet te verbergen als het niet werkt. Je kan er ook een fallback voor maken natuurlijk.  

## Wat is Progressive enhancement en hoe pas je het toe?
Progressive enhancement is dat je de code schrijft in 3 lagen. Je begint met je html. Deze moet semantisch zijn en als de basis, dus je html, goed staat kan je door naar je css. Hier pas je de styling toe. Je maakt het mooier en fijner voor de gebruiker maar je blijft er wel voor zorgen dat de core functionaliteiten het blijven doen. Hetzelfde geldt voor javascript. Dat is de derde en laatste stap. Hierin maak je de website helemaal “wauw”. 

Als je op deze manier gaat werken is het heel belangrijk om je te houden aan deze volgordes. Je kan al snel dingen gaan doen in javascript die misschien ook haalbaar zijn in css. Het is ook belangrijk om te beseffen dat niet iedereen javascript aan heeft staan, hetzelfde geldt voor css. Jouw (belangrijke) content moet ten alle tijden, of eigenlijk situaties beschikbaar zijn en blijven en zo is dat ook voor de doelen die iemand wilt behalen op de website. 
