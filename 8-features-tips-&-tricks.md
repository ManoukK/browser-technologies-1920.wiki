Dit zijn de tips en tricks voor de 8 features die we in de les hebben onderzocht en hebben besproken. Ik heb cookies en local storage samengevoegd omdat je dat niet los van elkaar kan testen.  

## 1. Afbeeldingen 
- Gebruik alt tekst in de img tag. 
- Geef een background color mee in css zodat diegene nog wel “iets” ziet. 
- Zet geen linkjes in de img tags.
- Als je svg kan gebruiken. Gebruik dat. 
- Geef een width en height mee op de afbeeldingen in css.
- Let op de resolutie. Als de resolutie lager kan zonder dat het opvalt doe dat dan. 

## 2. Custom fonts 
- De fallback is de default font van de browser. 
- Maak gebruik van font-family en font-display in css.
- Is een custom font wel echt nodig? Zo niet doe het dan liever niet. 
- Maak gebruik van fallback fonts in je font family. 
- Icon fonts zijn niet handig om te gebruiken. Al helemaal niet voor screenreaders.

Zo zorg je voor fallback fonts. Eerst kijkt de browser of Ariel ingeladen kan worden, dan Helvetica en als deze twee niet mogelijk zijn wordt sans-serif ingeladen. 
```css
font-family: Arial, Helvetica, sans-serif;
```

## 3. Kleur en kleurenblind 
- Zorg voor goed contrast 
- Als kleur belangrijk is maak dan ook gebruik van patronen (of tekst, iconen of iets anders visueels behalve kleur. Kortom, je moet niet alleen afhangen van kleur)
- Test jouw kleuren op de website met de chrome plugin colorblinding. 

## 4. Muis/trackpad 
- Zorg ervoor dat de html semantisch geschreven is.
- Maak gebruik van een onzichtbaar linkje om naar de main content te gaan. Het linkje wordt pas met een key event geactiveerd/zichtbaar. 
- Gebruik in javascript onfocus en blur. Als het goed is werkt dit zowel met muis als met het toetsenbord. 
- Kijk uit met tabindex. Als je het wilt gebruiken geef dan het cijfer 0 mee. Dit zorgt ervoor dat het op semantische volgorde staat met de andere elementen die ook aanspreekbaar zijn met het toetsenbord.  
- Een iframe kan ook aanspreekbaar zijn met het toetsenbord. Let hier op.  
- Let op focus en focus-within. Dit kan je helemaal op jouw manier stylen maar haal het niet weg. Zo weet iemand niet meer waar hij is in jouw website. 
- Als je iets wilt verbergen maar het moet nog wel zichtbaar zijn voor het toetsenbord gebruik dan opacity 0.
- Als je hover gebruik, gebruik dan ook focus. 
- Let ook op touch. Hoe ziet dan de css en javascript eruit?

## 5. Netwerk (langzaam)
- Maak gebruik van een skeleton UI. 
- Geen een img een width en een height zodat je geen “popcorn” effect krijgt. 
- Je kan ervoor zorgen dat de website (deels) offline word opgeslagen. (Twitter werd als voorbeeld gegeven) 
- Check hoe groot/zwaar jouw website is. Dit kan effect hebben wanneer iemand langzaam internet heeft. 
- Maak gebruik van html parsen en blocking requests. (Hier wordt uitgelegd wat het is: https://stackoverflow.com/questions/3050954/blocking-request) 

## 6. Geen javascript 
- Zorg dat de (hoofd) functionaliteiten ook werken zonder javascript en gebruik javascript voor extra features. 
- Geef feedback of een error over dit “probleem”.
- Werk met progressive enhancement. 
- Maak gebruik van de noscript tag in html. Op deze manier kan je togglen tussen een goede site zonder javascript en met javascript zonder dat het voor de gebruiker heel erg opvalt. 

## 7. Cookies en 8. Local storage 
- Cookies is voor persoonlijke data. (Zoals accounts)
- Local storage kan uitgelezen worden door externe scripts. 
- We kunnen er volgens mij hier verder niet veel aan doen. 

### Dit zijn de bevindingen uit mijn groepje
Ik heb meer bevindingen in mijn eigen lijstje toegevoegd toen we het met de klas gingen bespreken. 

![photo_2020-03-13_10-54-53](https://user-images.githubusercontent.com/45541885/76610380-1b9bbb00-6519-11ea-8d8b-49d6366cde7c.jpg)