# Devices 

### De Nexus tablet 
> You are using Chrome 80 on a HTC nexus 9 running Android 7.11

> Mozilla/5.0 (Linux; Android 7.1.1; Nexus 9) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.132 Safari/537.36

Over het algemeen werkte mijn website soepel op de tablet. Alles kwam eruit te zien zoals ik had bedoelt. 1 button was een beetje "misplaatst" maar dat was niet storend. Dat kwam omdat ik deze absolute had geplaatst en de container eromheen kleiner was geworden doordat ik had aangegeven in procenten. 

Het laden van de api duurde wel wat langer dan op mijn computer maar dat was niet een heel groot probleem. Of storend. 

Verrassend genoeg deed de print knop het ook. Wat je dan uitprint is wel groter dan als je het print via de laptop. 

Hover animaties deden het helaas niet want ik had in mijn code geen rekening gehouden met touch interactie. 

### De Nokia mobiel
> You are using Mobile Internet Explorer 11.0 on a Nokia Lumia 620 running Windows Phone 8.1

> Mozilla/5.0 (Mobile; Windows Phone 8.1; Android 4.0; ARM; Trident/7.0; Touch; rv:11.0; IEMobile/11.0; NOKIA; Lumia 620) like iphone OS 7_0_3 Mac OS X AppleWebKit/537 (KHTML, like Gecko) Mobile Safari/537

Op de Nokia zag je eigenlijk helemaal geen styling. Behalve de schuine tekst styling en dat het smaller was omdat ik dat zo had gemaakt voor op de laptop. Het is gek om te zien dat bijna geen elke css werkt in de browser. Ook de interactie en de animaties deden het niet. Javascript werd ook niet in geladen. Dit zorgde ervoor dat ik de articles van de boeken niet kon bekijken. Omdat ik deels content via javascript heb gerenderd (buiten de api om) miste ik ook die teksten. Dit zou eigenlijk niet mogen. 

Hier zie je dat er minimale styling op de website zit. De afbeeldingen die ik via html inlaad worden wel getoond. De rest van de afbeeldingen krijg je niet te zien op de site. De print knop kon ik helaas ook niet gebruiken. 

![photo_2020-03-12_14-07-19](https://user-images.githubusercontent.com/45541885/76526636-264d4600-646e-11ea-9850-7ab9758dd78b.jpg)

![photo_2020-03-12_14-07-17](https://user-images.githubusercontent.com/45541885/76526647-28afa000-646e-11ea-9dc1-63d1f992484b.jpg)


### De iPod touch
> You are using Safari on an Apple iPod touch running iOS 6.1.3

> Mozilla/5.0 (iPod; CPU iPhone OS 6_1_3 like Mac OS X) AppleWebKit/536.26 (KHTML, like Gecko) Version/6.0 Mobile 10B329 Safari/8536.25

Op de iPod kreeg ik helemaal geen styling te zien. Niks van css en javascript werd ingeladen waardoor de website gewoon zwart witte tekst was. De afbeeldingen die ik in mijn html had gezet kreeg ik wel te zien maar de afbeeldingen die ik in css had gezet werden niet getoond want heel css werd niet getoond. 

Ook de print knop deed het niet. Dit gebeurd ook met css dus het is eigenlijk wel logisch dat het niet werkt. 

Hier zie je hoe mijn website reageert op een klein device in safari. 

![photo_2020-03-12_14-07-12](https://user-images.githubusercontent.com/45541885/76526710-40872400-646e-11ea-8b50-d3a04f58e970.jpg)

![photo_2020-03-12_14-07-10](https://user-images.githubusercontent.com/45541885/76526713-4250e780-646e-11ea-84e9-8479bf008390.jpg)

### Hoe kan ik deze problemen oplossen?
De website moet in ieder geval zo gemaakt worden dat alle content beschikbaar is ook zonder css en javascript. Dat is mijn mijn website nu niet het geval. Ik render ook html content met javascript wat niet met de api te maken heeft. Dat is niet handig. 

Ook is het fijn voor de gebruiker om een foutmelding te krijgen dat de api niet geladen kan worden. Ik weet wat er op de site moet staan maar als iemand dat niet weet dan is het eigenlijk een hele gekke website. 

# Browsers (op mijn laptop)

### Chrome 
Op Chrome heb ik mijn browser gemaakt en getest waardoor het werkt zoals ik het wil. Daarom wil ik 3 andere kiezen om ECHT te testen. Hierna zal ik wel Chrome gebruiken om de screenreader te testen en de 8 features te testen. 

### Firefox 
In Firefox zie ik alles en doet het alles. De styling is zoals het hoort en javascript doet het ook prima! Ook met responsive doet alles het prima. Ik merk dat Firefox wel kleiner kan schalen dan Chrome. Wanneer het scherm erg klein word breekt mijn site op sommige plekken. 

De animaties en interactie doet het voor de rest ook prima. 

![Schermafbeelding 2020-03-12 om 15 14 12](https://user-images.githubusercontent.com/45541885/76533502-7af5be80-6478-11ea-82c1-ba3cee252ecc.png)

### Safari
In Safari merk ik dat er wat "extra" css regels zijn toegevoegd. De tekst in de print button word wit zodra ik erop klik. Dit heb ik niet ingesteld in mijn css. Ook is die button niet sticky. In Chrome en Firefox wel. Voor de rest werkt alles wel prima. Animaties doen het. De api laad in en ik krijg alle content te zien, ook wat in javascript zit. 

Alleen ik merk bijvoorbeeld met de print button dat sommige dingen een andere styling heeft. Hier moet je wel opletten als je een website gaat bouwen. 

Ik kon helaas geen screenshot maken van de button. 

### Brave
In Brave doet alles het heel goed. Ik zie geen styling die door de browser word toegevoegd en alle css en javascript doet ht prima. Ik mis geen content dus dat is fijn. 

### Conclusie 
Ik merkte niet echt problemen bij de verschillende browsers. Het enige wat ik merkte was dat Safari andere styling toepast dan de andere browsers. Of ten minste eigen styling wat ik kon zien waarschijnlijk hebben de andere browsers ook eigen standaard styling alleen heb ik daaroverheen gestyled. 

# Screenreader
Ik vond de screenreader wel even wennen om ermee te werken. Ik kwam er ook snel achter dat mijn website er helemaal niet geschikt voor is. Zo had ik bijvoorbeeld een a linkje in een p staan en dan zegt de screenreader ook tussendoor koppeling... Ikzelf vind dat niet prettig luisteren. Ook had ik dat de screenreader elke enter voorlas in plaats van het hele stukje tekst, wat ik verwachtte. De labels worden niet gezien als buttons waardoor er content gemist word. De labels worden wel voorgelezen maar hebben verder geen toegevoegde waarde als je er niet op kan klikken. 

De screenreader heeft ook veel moeite op alle articles met boeken erin voor te lezen. Ik vermoed dat het komt omdat die content uit de api komt. Ook liep mijn screenreader vast op het typeveld waar je niet op ender kon drukken met het toetsenbord. Dat is ook niet zo slim van mij. 