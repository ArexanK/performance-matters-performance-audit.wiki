
<img width="1119" alt="Screenshot 2023-04-20 at 10 47 11" src="https://user-images.githubusercontent.com/94745953/233312345-390dc05a-40a8-4bb5-baf5-562a84d0afb6.png">

<img width="1117" alt="Screenshot 2023-04-20 at 10 47 45" src="https://user-images.githubusercontent.com/94745953/233312400-43ad9121-e0bc-4057-9591-e41419ff1393.png">









# Largest Contentful Paint (LCP)

Wat is LCP?
Largest Contentful Paint (LCP) meet hoe lang het duurt voordat het grootste element op een webpagina verschijnt. Het is belangrijk omdat het de laadsnelheid van een pagina beïnvloedt en de gebruikerservaring kan verbeteren of verslechteren. Een goede LCP-score betekent dat de pagina snel genoeg laadt zodat gebruikers niet lang hoeven te wachten om belangrijke informatie te zien. Om de LCP te verbeteren, kunnen webontwikkelaars afbeeldingen en video's optimaliseren, de reactietijd van de server verminderen en een content delivery network (CDN) gebruiken.

## Waaruit bestaat LCP?
* Afbeeldingen, zoals <img>, <figcaption>, <figure> of in <svg> elementen
* Video’s, met <video>
* Wanneer een achtergrond ingeladen wordt met url()
```
* Paragrafen, met <p>
* Headings, zoals <h1>, <h2>, <h3>,…
* Lijsten, aangeduid met <li>, <ul> <ol>, <dd>, <dl>, <dt>
* Sectie van de pagina, zoals <section>, <footer>, <header>, <hgroup>, <aside>, <main>, <nav>, <div>, <table>.
* En andere elementen, zoals <hr>, <address>, <article>, <blockquote>, <details>, <dialogue>, <fieldset>, <form> en <pre>.
```

## Hoe kan je LCP verbeteren?
* De laadtijd van afbeeldingen / video’s verbeteren, gebruik een CDN, verbeter de Cache van je elementen, of gebruik rel=”preconnect” voor third-party elementen.* Optimaliseer afbeeldingen gebruik WEBP en Avif. 
* Gebruik Async of Defer voor Javascript-bestanden of plaats javascript bestanden lager of onderaan in de code wanneer deze niet nodig is voor content boven de vouw, of minimaliseer CSS-bestanden.


### Analyse Webflow:

<img width="1041" alt="Screenshot 2023-04-25 at 16 40 52" src="https://user-images.githubusercontent.com/94745953/234313279-e837a00e-bbae-4b4d-a668-70735998d435.png">


# Cumulative Layout Shift (CLS)
Wat is CLS? 
Cumulative Layout Shift (CLS) meet de visuele stabiliteit van een webpagina tijdens het laden. Het meet de onverwachte verschuiving van elementen op de pagina, wat kan leiden tot een slechte gebruikerservaring. Een lage CLS-score betekent dat de pagina stabiel en consistent blijft tijdens het laden, terwijl een hoge score aangeeft dat de pagina onstabiel is en de inhoud verschuift. Om CLS te verbeteren, kunnen webontwikkelaars de grootte en positie van elementen op de pagina bepalen, zodat ze tijdens het laden niet onverwacht verschuiven.

## Waaruit bestaat CLS?
Over het algemeen zijn de meest voorkomende oorzaken van een hoge CLS-Score mediabestanden en advertenties. Wanneer je bijvoorbeeld een afbeelding met een hoge resolutie uploadt maar vergeet de hoogte en breedte op te geven, kan dit te opmaak van je pagina verstoren.


## Hoe kan je CLS verbeteren? 
De beste manier is om de hoogte- en breedte van de afbeeldingen aan te geven en ze zo bij te snijden zodat ze al de juiste afmetingen hebben. Op deze manier hoeft de browser geen tijd te besteden aan het aanpassen en verwerken van afbeeldingen.
De juiste afmetingen instellen van een afbeelding. Width en height gebruiken en Webp en Avif images. 

### Analyse Webflow:

<img width="1274" alt="Screenshot 2023-04-25 at 16 37 57" src="https://user-images.githubusercontent.com/94745953/234312132-d1986b54-a331-46bc-878b-8c0164298ff8.png">



# First Contentful Paint (FCP)
Wat is FCP?
First Contentful Paint (FCP) meet hoe lang het duurt voordat de eerste inhoud van een webpagina zichtbaar wordt voor de gebruiker tijdens het laden. Het is een maatstaf voor de laadsnelheid van een pagina en meet hoe snel de gebruiker feedback krijgt van de website. Een lage FCP-score betekent dat de pagina snel laadt en de inhoud snel zichtbaar wordt, terwijl een hoge score aangeeft dat de pagina traag is en de gebruiker lang moet wachten voordat er inhoud zichtbaar wordt. Om FCP te verbeteren, kunnen webontwikkelaars het gebruik van bronnen zoals afbeeldingen en scripts minimaliseren, caching implementeren en de reactietijd van de server verminderen.

## Hoe kan je FCP verbeteren?
De eerst is de downloadtijd verminderen van gebruikte bronnen. De tweede is het zo veel mogelijk vermijden van blokkerende elementen.
CSS is standaard een blokkade voor het weergeven van de website. Dat wil zeggen dat eerst de gehele CSS code geladen moet worden door de browser voordat er überhaupt enige content te zien valt. 

### Analyse Webflow:

<img width="1004" alt="Screenshot 2023-04-25 at 16 44 04" src="https://user-images.githubusercontent.com/94745953/234313973-874f8020-1710-4f88-abf9-15c398012a45.png">



# Speed Index (SI)
Wat is SI?
Speed Index (SI) is een maatstaf voor de algehele snelheid van een webpagina. Het meet hoe snel de inhoud van de pagina zichtbaar wordt voor de gebruiker tijdens het laden. Een lage SI-score betekent dat de pagina snel laadt en de inhoud snel zichtbaar wordt, terwijl een hoge score betekent dat de pagina langzaam laadt en de inhoud langzaam zichtbaar wordt. Om de SI-score te verbeteren, kunnen webontwikkelaars de laadtijd van de pagina verkorten door bijvoorbeeld het gebruik van caching, het minimaliseren van de grootte van afbeeldingen en scripts en het gebruik van een content delivery network (CDN).

## Hoe kan ik SI verbeteren?


### Analyse Webflow:



# Total Blocking Time (TBT)
Wat is TBT? 
Total Blocking Time (TBT) meet hoeveel tijd een webpagina blokkerend gedrag vertoont, wat betekent dat de pagina tijdelijk niet reageert op de interacties van de gebruiker. TBT is een belangrijke maatstaf voor de gebruikerservaring, omdat het de tijd meet waarin de pagina niet bruikbaar is. Een lage TBT-score betekent dat de pagina snel reageert op de interacties van de gebruiker, terwijl een hoge score aangeeft dat de pagina traag is en niet goed reageert. Om TBT te verbeteren, kunnen webontwikkelaars de JavaScript-taken die blokkerend gedrag veroorzaken, opdelen in kleinere taken, de verwerkingstijd van JavaScript verminderen en het aantal verzoeken aan de server verminderen.

## Hoe kan ik TBT verbeteren?
* Gebruik zo min mogelijk JavaScript.
* Gebruik zo min mogelijk externe scripts.
* Verwijder niet gebruikte Google Fonts.


### Analyse Webflow:
<img width="1319" alt="Screenshot 2023-04-25 at 16 39 17" src="https://user-images.githubusercontent.com/94745953/234312610-d8931348-dff4-482a-8846-dd82abe2ca56.png">





# Wat heb ik bij Webflow gevonden?( Diagnostics & Opportunities)

<img width="1161" alt="Screenshot 2023-04-20 at 11 01 29" src="https://user-images.githubusercontent.com/94745953/233316597-6321b105-63f6-4468-a89c-1b07ffae56ec.png">

<img width="1040" alt="Screenshot 2023-04-20 at 11 03 57" src="https://user-images.githubusercontent.com/94745953/233316659-6d5e9ea2-2685-4f17-968d-7fffee85b55d.png">














