# Geen muis of trackpad

## Welke problemen veroorzaakt het?
Als iemand niet door jouw site kan navigeren via toetsenbord zorgt dit ervoor dat jouw content op de site (bijna) niet beschikbaar is voor diegene. 

Iemand kan veel redenen hebben om het toetsenbord niet te gebruiken en daar moet je mee rekening houden. 

#### Waar mensen tegenaan lopen wanneer zij geen muis gebruiken:
- Photoshop is super moeilijk zonder muis
- Op heel veel forums moest je op ctrl + f drukken om naar die pagina te gaan. (Dit zou gewoon met enter moeten)
- Soms zit content verstopt onder een hover en kan je er met een keyboard er nooit bij (voorbeeld is de youtube audio regelaar. Met hover zie je een mute knopje met met een keyboard niet) 
- Onzichtbare links in de websites werken niet fijn als je alleen met toetsenbord navigeert. 
- Het kan lang duren voordat iemand bij de content is. (Na alle tabs van de navigatie en wellicht andere elementen)

### Hoe kan je het testen?
Je kan het testen door simpelweg je muis niet te gebruiken. Je kan je muis/trackpad ook uitzetten in de instellingen van je laptop. 

Probeer nu door een website te navigeren zonder je muis. Blijft alles duidelijk en toegankelijk? Dan gaat het goed. 

## Sites waarbij het problemen oplevert en hoe je dit kan oplossen

### Google
Google heeft over het algemeen dat je goed kan navigeren door de resultaten. Het enige probleem is dat zij een “openklap” stukje hebben met vragen erin over het onderwerp wat je zoekt. Zodra je door alles heen tabt en je komt bij dit blokje dan raak je de focus kwijt van waar jij bent met je tabs. Dit komt omdat deze blokken niet gehighlight worden als het de focus heeft. 

![Schermafbeelding 2020-03-11 om 11 25 54](https://user-images.githubusercontent.com/45541885/76610686-92d14f00-6519-11ea-862d-673ca9c076d7.png)

In deze link kan je het testen maar je kan ook bijna elk random onderwerp googlen en het dan testen. 
https://www.google.com/search?sxsrf=ALeKk0007g_793ss-LO8W3zDzy3vfWpikA%3A1583922043557&ei=e7toXvXRIY3XkwWEp57gDg&q=how+many+users+dont+use+a+mouse+&oq=how+many+users+dont+use+a+mouse+&gs_l=psy-ab.3..35i39.13680.14110..14383...0.0..0.63.195.4......0....1..gws-wiz.Ke5kbUrVnOM&ved=0ahUKEwi1-4e2mZLoAhWN66QKHYSTB-wQ4dUDCAs&uact=5 

Later zag ik dat dit probleem was op gelost en dat alles weer een focus kreeg. 

#### Hoe op te lossen?
Dit kan je heel makkelijk oplossen met :foces in css. Het zou heel goed kunnen dat zij de outline op none hebben in css. Dat kan je doen maar dan moet je wel je eigen styling voor terug geven. 

### Bol.com
Bol.com heeft het probleem dat als jij op een item zoekt en je wilt daarin filteren dat het heel moeilijk gaat. Je moet heeft door de hele pagina tabben tot je bij het filtermenu komt. Dit is heel irritant als je geen muis kan gebruiken want het eerste wat je vaak wilt doen als je jouw zoekresultaten krijgt is daarbinnen filteren. 

Als je eenmaal in het filtermenu zit, valt het niet snel op waar jij met jouw tab bent. De focus hebben zij alleen gezet op de checkbox en het liefst had ik gezien dat zij dat ook op de labels hadden gezet. Dan valt het meer op waar je bent want ik had dat eerst helemaal niet in de gaten. 

Verder kon ik ook niet het kleine menutje uitklappen die in het filtermenu staat. Dat is ook helemaal niet fijn want zo mis je content als je geen muis kan gebruiken. 

Test hier zelf hoe het werkt op bol.com https://www.bol.com/nl/s/?page=1&searchtext=viltstiften&view=list&rating=all
#### Hoe op te lossen?
Het eerste probleem is op te lossen door het html structuur anders te zetten. Nu staat het filtermenu onderaan in de pagina. Dit kunnen ze gewoon boven de artikelen zetten en zo kan je met tab gelijk naar het filtermenu. Wat ze ook hadden kunnen doen is in het “geheime” menu bar een linkje kunnen zetten naar het filtermenu. 

Ik nog in inspect niet vinden hoe bol.com omging met focus en focus-within. Maar om in het filtermenu duidelijk aan te geven hadden ze de focus kunnen leggen op de span om de checkbox heen. Dit moet je nog wel styling zodat het duidelijk wordt voor gebruikers. 

Mijn derde probleem was dat ik het kleine menutje niet kon uitklappen zonder muis. Ik zag dat dit een label was en na wat googlen kwam ik erachter dat een label wel een focus heeft. (Dit moet ik zelf nog testen) Maar dit probleem kan je eigenlijk ook oplossen met focus in css. 


### Zalando
Zalando doet het aardig goed. Ik kan prima door de site navigeren zonder muis. Het enige nadeel is dat ik door het menu moet tabben. Dat is geen probleem alleen je moet langs je winkelwagen tabben en wanneer je daar bent krijg je een soort “pop-up” die je niet meer weg kan klikken tenzij je op de button binnen de pop-up klikt. 

![Schermafbeelding 2020-03-11 om 13 17 00](https://user-images.githubusercontent.com/45541885/76610758-b1cfe100-6519-11ea-9202-175e411ef621.png)

#### Hoe op te lossen?
Ze hadden een kruisje in de pop-up kunnen zetten of dat de pop-up luistert naar de focus met het idee dat het weg gaat als het geen focus meer heeft. Want om elke keer op een kruisje te klikken is ook een beetje vervelend. 

### Notities
#### Quick fixes voor het algemene tab probleem
- Focus en focus-within. 
- Je kan een onzichtbare “menu” maken waarin de gebruiker gelijk naar bepaalde content kan tabben zonder door de hele pagina heen te gaan. (Facebook heeft dit heel goed gedaan maar ook bol.com)
- Html in de goede volgorde zetten

#### Keyboard shortcuts die je kan gebruiken:
- cmd (of ctrl) + L = focus ligt nu in je zoekbalk van je browser
- Scrollen kan je met de pijltjes toetsen doen
- Met tab selecteer je de “interacties”
- Je kan terug tabben met shift ingedrukt
- Met space kan je togglen of een element open en dicht klappen

#### Bronnen: 
- https://www.accessibility-developer-guide.com/knowledge/keyboard-only/browsing-websites/
- https://www.vice.com/en_us/article/d3m8ga/i-stopped-using-a-computer-mouse-for-a-week
- https://www.smashingmagazine.com/2018/07/web-with-just-a-keyboard/
- https://www.itworld.com/article/2826902/7-days-using-only-keyboard-shortcuts--no-mouse--no-trackpad--no-problem-.html
