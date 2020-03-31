# Shirt Designer

[Shirt Designer](https://shirt-designer.herokuapp.com/) is een site waarmee je zelf een nerdy t-shirt kan ontwerpen. Je kunt de t-shirt opslaan, en de volgende keer dat je de site bezoekt weer verder kunt aan de hand van een code. Je kunt er ook voor kiezen om de url te bookmarken.

## use case

Ik wil mijn eigen t-shirt-met-nerdy-tekst kunnen ontwerpen, printen, opslaan, en een volgende keer dat ik de site bezoek kunnen gebruiken.

## Feedback

1. In hoeverre is mijn HTML semantisch, soms kan het namelijk zijn dat ik iets voor het gemak doe. En vergeet ik het semantische aspect.
2. Tips voor goede resources over semantisch HTML. Vaak gaan meeste niet verder dan simpel section > article. Maar wat gebeurt er als ik een wat grotere website heb waar meer wordt genest.

## features

Gebruikers kunnen hun ontwerp

- opslaan
- op een latere punt aanpassen
- printen

## schetsen

Hieronder heb ik de 3 lagen geschetst, volgens het principe van Progressive Enhancement. Waarbij de eerste laag bestaat uit alleen HTML, vervolgens met CSS en als laatst komt er Javascript bij te pas. Het idee is dat de hoofdfunctionaliteiten voor iedereen zou moeten werken ongeacht wat voor device of browser ze gebruiken.

### HTML

<img width="600" src="[https://user-images.githubusercontent.com/8554238/76965364-6f950e00-6924-11ea-9261-12d733d5d9aa.jpg](https://user-images.githubusercontent.com/8554238/76965364-6f950e00-6924-11ea-9261-12d733d5d9aa.jpg)">

### HTML en CSS
<img width="600" src="[https://user-images.githubusercontent.com/8554238/76965364-6f950e00-6924-11ea-9261-12d733d5d9aa.jpg](https://user-images.githubusercontent.com/8554238/76965364-6f950e00-6924-11ea-9261-12d733d5d9aa.jpg)">

### HTML, CSS en Javascript

<img width="600" src="[https://user-images.githubusercontent.com/8554238/76965344-6ad05a00-6924-11ea-830d-70cc12045f37.jpg](https://user-images.githubusercontent.com/8554238/76965344-6ad05a00-6924-11ea-830d-70cc12045f37.jpg)">

## Code

### HTML

Als gebruikers CSS en Javascript uit hebben staan of als gebruikers een screenreader gebruiken, kunnen ze nog steeds een t-shirt ontwerpen.

![https://user-images.githubusercontent.com/8554238/77163112-b19d8b80-6aad-11ea-9341-eee7e69fabf3.png](https://user-images.githubusercontent.com/8554238/77163112-b19d8b80-6aad-11ea-9341-eee7e69fabf3.png)

### Opslaan

Gebruikers kunnen tussentijds of aan het eind hun ontwerp opslaan.

### Aanpassen

Op het moment dat gebruikers hun ontwerp opslaan worden doorgestuurd naar de detail pagina met het ontwerp die ze gemaakt hebben. Daar krijgen ze een code zien waarmee ze op een latere stadium de t-shirt verder kunnen ontwerpen of aanpassen. Dit maakt het gemakkelijker voor de gebruiker om in te vullen. Ook kunnen ze de URL gebruiken/opslaan om het aan te passen.

### HTML en CSS

![image](https://user-images.githubusercontent.com/8554238/78040590-f1972500-736f-11ea-91fe-982a42862059.png)

Als er alleen HTML en CSS aanstaan zal de applicatie er iets leuker uit zien. Maar de hoofdfunctionaliteiten zullen gewoon blijven werken, het ziet er alleen iets beter uit.

### Javascript

![image](https://user-images.githubusercontent.com/8554238/78040673-0d023000-7370-11ea-9bdc-a32fa6003496.png)

Op het moment dat gebruikers ook Javascript hebben, is het mogelijk om de resultaat meteen te zien. En krijgen ze in feite van te voren te zien hoe een shirt eruit komt te zien. Dit is een extra laag, maar zonder dit zal de website nog steeds werken, ookwel progressive enhancement.

## Browser

Hieronder heb ik een lijstje opgesteld met browser waar ik mijn applicatie heb getest.

### Desktop (Macbook)

### Chrome (is mijn default browser)

`Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.149 Safari/537.36`

### Firefox

`Mozilla/5.0 (Macintosh; Intel Mac OS X 10.14; rv:74.0) Gecko/20100101 Firefox/74.0`

### Safari

`Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_4) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/12.1 Safari/605.1.15`

### Mobiel (Iphone SE)
Chrome
`Mozilla/5.0 (iPhone; CPU iPhone OS 13_4 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) CriOS/75.0.3770.103 Mobile/15E148 Safari/605.1`

## Testen

### Screenreader

Het gebruik van een screenreader blijft lastig zeker omdat wij dit niet dagelijks gebruiken, maar als je het eenmaal door hebt gaat het prima. Alles wordt goed opgelezen, omdat er gebruik is gemaakt van labels. Daarnaast is de HTML semantisch wat ervoor zorgt dat het grotendeels al prima werkt.

![image](https://user-images.githubusercontent.com/8554238/78040167-5e5def80-736f-11ea-995f-8a6e240a9ab2.png)
![image](https://user-images.githubusercontent.com/8554238/78040093-425a4e00-736f-11ea-8156-6cf191e960a5.png)

### Contrast

Om het contrast te testen heb ik een tool gevonden waarmee je niet alleen contrast kan checken maar ook accessibility. Dit heb ik dan ook gebruik als richtlijn tijdens het maken van de applicatie.
![image](https://user-images.githubusercontent.com/8554238/78040184-6322a380-736f-11ea-8b35-717d516d8534.png)




#### Kleurenblind

Voor gebruikers die kleurenblind zijn. Zijn de kleuren wat lastig te zien maar dit vang ik op door gebruik te maken van labels als gebruikers hier overheen gaan met hun muis. Ook valt het shirtje een beetje weg, maar dit is meer een enhancement.

### Testen

Chrome en Firefox geven vrijwel dezelfde resultaten, als dit niet het geval was heb ik dit al opgelost.

`input:before`

Was bijvoorbeeld niet mogelijk in Firefox of andere browsers maar wel in Chrome, dit heb ik opgelost door een span te gebruiken mede, omdat dit meer een toevoeging is. Dit is ook het geval in safari waar `:before, :after` ook niet werk.

De website responsive maken is redelijk gelukt, alhoewel door tijdsnood zijn de input lastig te bedienen op een mobiel. De target is vrij klein.

## Conclusie

Het onderzoek en het programmeren werd mij iets teveel, waardoor ik hier en daar wat minder op de details kon letten als ik had gewild. Daarnaast had ik wat minder moeten focussen op de serverside, maar meer op de opdracht zelf.

Uiteindelijk is het mij vrij goed gelukt om iets neer te zetten, al zeg ik het zelf.  Daarnaast heb ik gemerkt hoe krachtig semantisch HTML is en je al heel wat verder komt als het gaat om accessibility. Ik vergeet zelf vaak dat er mensen zijn die een minder goede internetverbinding hebben of minder goed kunnen zien etc. Dankzij dit project zal ik er veel beter op letten en het vanaf het begin meteen goed doen, want zoveel meer werk is het niet (de eerste keer wel).