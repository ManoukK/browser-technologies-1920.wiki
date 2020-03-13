## Welke problemen veroorzaakt het?
Langzaam internet kan iedereen overkomen. Het kan tijdelijk zijn. Je rijd bijvoorbeeld ondergronds met het openbaar vervoer. Of je zit op een wifi netwerk wat even heel druk is. Maar je kan ook “altijd” langzaam internet hebben. Je hebt bijvoorbeeld een heel goedkoop wifi pakket waardoor je dus ook minder bandbreedte hebt voor je internet. Of je leeft in een land wat sowieso slecht internet bereik heeft. 

#### Waar mensen tegenaan lopen wanneer zij langzaam internet hebben:
(Ik kon niet echt dingen vinden waar mensen tegenaan liepen dus ik heb mijn eigen bevindingen opgeschreven)
- De website is langzaam met laden maar laat ook geen content in totdat alles is geladen.
- Je denkt dat je op een knop klikt maar vervolgens wordt er nog wat ingeladen en “springt” de knop naar onder en klik je op iets anders.
- Geen reactie of je ergens op hebt geklikt. (geen loading state)


## Hoe kan je het testen?
Je kan met inspect naar network. Daar kan je jouw internet slomer zetten of zelfs uit zetten. Op deze manier kan je jouw eigen website testen op langzaamheid en hoe het ermee omgaat. 

## Sites waarbij het problemen oplevert en hoe je dit kan oplossen
### Mediamarkt
Bij de mediamarkt zie je een tijdje een witte pagina. Vervolgens komt de header en de footer in beeld en zie je daarna alles verspringen. Dit is niet mooi maar kan voor de gebruiker ook irritant zijn. Ik vermoed dat de main op hun pagina wordt geladen met javascript want het komt pas op het laatst en je ziet even alle content verspringen. Je ziet bij hun ook een hele lange tijd een witte pagina als je op iets klikt. 

Hier kan je het zelf testen: https://www.mediamarkt.nl/

#### Hoe op te lossen?
De witte pagina kunnen ze oplossen door een loading state te laten zien. Misschien zelfs eentje die laat zien hoever de pagina is met laden. Zo weet je als gebruiker waar je aan toe bent. 

Dat de content verspringt kunnen ze lossen door het gewoon in de html te plaatsen. Als dat niet mogelijk is kunnen ze ook gebruik maken van een skeleton UI. Dan heeft elk element al een plekje en moet het alleen nog ingevuld worden. Nu zie je niet dat het verspringt en weet je wat je kan verwachten. 

### Reddit
Reddit wordt echt onwijs langzaam als je het internet op slow zet vooral als je op een post klikt. Ik denk dat het langzaam wordt omdat het grote afbeeldingen kunnen zijn en veel comments kan hebben. Het probleem met reddit is vooral dat het niks laat zien totdat alles is geladen. 

#### Hoe op te lossen?
Ik denk dat reddit al een stuk sneller wordt wanneer content (en dus ook comments ect.) pas wordt geladen als de gebruiker daar is met de scroll. Hier word uitgelegt hoe je dat kan doen met jquery: https://wisdmlabs.com/blog/progressively-load-content-scroll-using-jquery/

### OBA
Zodra je op de oba komt lijkt alles geladen te worden. De teksten zijn leesbaar in beeld en alles staat zoals je denkt hoe het hoort. Dan springen er ineens foto’s in wat heel irritant is. Zo kan je “per ongeluk” om een link klikken terwijl je eigenlijk op een andere wilde klikken. Niet alleen met klikken is het vervelend maar ook met scrollen. Als je al scrolled voordat de afbeeldingen zijn ingeladen kom je op een gegeven moment op een hele andere plek op de pagina. 

#### Hoe op te lossen?
Het afbeelding probleem heet lazy loading. CSS-tricks heeft hier een artikel over geschreven en hoe je dit kan vermijden. https://css-tricks.com/preventing-content-reflow-from-lazy-loaded-images/ 
- Een manier om dit probleem op te lossen is door scr te vervangen voor data-scr. Op deze manier weet javascript wanneer afbeeldingen ingeladen moeten worden (wanneer jij naar die content scrolled) 
- Je kan ook een placeholder gebruiken met de :before css tag. Op deze manier kun je stylen wat er gebeurd als een afbeelding nog niet is ingeladen. 
- Je zou ook een width en height aan de afbeelding mee kunnen geven. 

### Notities
#### Quick fixes voor het algemene langzame internet probleem (hoe maak je jouw website sneller ondanks slome internet):
- Je kan je website minimalistisch houden door weinig css en javascript erin te zetten. 
- Twee websites maken 1 volledige en 1 die alleen de basis laat zien. 
- Maak een mobile first ontwerp en ga daarna verder naar tablet en pc. Zo voorkom je extra features die misschien helemaal niet nodig zijn. 
- Gebruik lagere resoluties voor afbeeldingen. 
- Laad javascript synchroon in en zorg dat het ook werkt zonder javascript. 
- Maak gebruik van een skeleton UI als de content nog moet laden

#### Bronnen: 
- https://www.smashstack.com/articles/life-in-the-slow-lane-web-designs-for-slow-internet-connections/
- https://www.monitis.com/blog/8-ways-to-improve-your-website-performance/
- https://css-tricks.com/preventing-content-reflow-from-lazy-loaded-images/
