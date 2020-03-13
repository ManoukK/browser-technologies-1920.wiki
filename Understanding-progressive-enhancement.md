> Link naar het artikel: https://alistapart.com/article/understandingprogressiveenhancement/

In het artikel worden twee manieren van coderen uitgelicht waarvan er een progressive enhancement is. Hier gaat de schrijver en ook dieper op in maar ik wil kort ook even de andere manier opschrijven. 

### Graceful degradation perspectief
- Focus op websites bouwen voor de moderne browser. 
- Testen op oude browsers gebeurd pas veel later in het proces. 
- Mensen op andere browsers krijgen hierdoor een mindere/slechte ervaring. 

### Progressive enhancement perspectief
- Focus op de content (that's it ;P ) 

Progressive enhancement word uitgelegd als een pinda MM. Je begint met de content (de pinda) en daar bouw je alles omheen. Je hebt daarin 3 verschillende fases. 

#### De pinda (de content)
De content op de website moet beschikbaar zijn voor (bijna) iedereen. Ook al zorgt dit voor een basis ervaring. deze basis ervaring hoeft niet per see slecht te zijn want alle content blijft beschikbaar voor diegene. 

#### De chocolade (presentatie oftewel css)
Voor mensen die de css/styling kunnen zien en ervaren moet je ervoor zorgen dat het werkt zonder javascript. Dat kunnen zij uit hebben staan waardoor de interactie en ervaring heel anders kan zijn. 

#### De coating (client side scripting oftewel javascript) 
Hier komt pas javascript van te pas. Probeer javascript alleen te gebruiken om de ervaring nog beter te maken. Dit moeten features zijn die iets toevoegen (want te veel javascript is ook niet goed) maar het moeten ook features zijn die iets extra's zijn. Zonder javascript zou alles het ook moeten doen en de belangrijkste content mag niet verstopt zitten in javascript.  

De javascript experience op het web kan in elke browser weer anders zijn. Dat heet unobtrusive javascript. 

#### Wat is nu progressive enhancement?
Ik vond de pinda zelf een beetje vaag maar ik begrijp wel wat progressive enhancement is. Ik probeer het hier even in mijn eigen woorden te omschrijven. 

Progressive enhancement is een manier van coderen en structuur die ervoor zorgt dat jouw website zonder problemen ook werkt zonder javascript en uiteindelijk css. 

Hoe ga je te werk?
- Maak semantische html en zorg dat alle content op deze manier al beschikbaar is. Kan je het verhaal/website nu volgen met alleen html? Dan is dat goed.
- Nu komt de styling. Hier maak je alles mooi en zoals jij wilt. Blijft het verhaal/website te volgen nu je er styling overheen hebt gegooid? Dan is dat goed!
- Als laatste komt javascript. Dit zijn de extra dingen van jouw site. Zorg ervoor dat jouw html/css interactie blijft werken nu je ook javascript toe past. 

In dit proces is het goed om af en toe een stapje terug te nemen en om te kijken of het nog steeds goed gaat zonder javascript of css. Je kan al snel dingen toepassen die effect hebben op jouw website wat nadelig kan zijn voor screen readers, kleuren, (toetsenbord) interacties en ga zo maar door. 

