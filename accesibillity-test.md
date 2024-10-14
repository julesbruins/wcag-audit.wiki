### Website Meer dan Bloemen
Ik heb de website [Meer dan Bloemen](https://meerdanbloemen.com/) bekeken. 

## **1) lighthouse test**
Uit de lichthouse test kwam een accessibility score van 85. De drie dingen die de test aangaf die niet correct waren was ten eerste het feit dat de [frame] of [iframe] elementen geen titel hadden. De tweede foutmelding was dat de links geen titel hadden. Als laatst was het kleurencontrast niet groot genoeg.

De [frame] en [iframe] elementen kan ik heel simpel gewoon een titel geven. Ditzelfde geldt voor de links zonder titel. Om het kleuren contrast te fixen kan ik de tekst groter maken (wat denk ik niet het probleem oplost, want de font is al groot) dus dan moet de kleur donkerder.

De dingen die wel positief uit de test kwamen waren de volgende:
* Het document had een <title>.
* Het document had een language ingesteld.
* Lijsten bevatten alleen li elementen en scriptondersteunende elementen.
* De li items vallen onder een ol, ul of een menu parent element.
* De touch elementen hebben de juiste sizing en spacing.
* Gebruikt ARIA-rollen alleen op compatibele elementen.
* Afbeeldingselementen hebben geen [alt]-attributen die overbodige tekst zijn.

## **2) handmatige test**
* De tab toets werkt op het begin prima. Het gaat het navigatie menu langs. Alleen na het navigatie menu is het eerst dat geselecteerd wordt de naam van het YouTube account van de video en alle elementen die hierin geselecteerd kunnen worden zoals de naam van de video, het kopiëren van de link, het afspelen op YouTube etc. Daarna na deze 3 video's gaat die gelijk door naar de links in de footer. 
* Er worden in de site geen [h1] t/m [h6] gebruikt. 
* Er wordt op de site niks beschreven over de default setting van de browser en er staat dus geen :focus in de code.
* De screen reader leest niet makkelijk de paragraaf voor als je met de tab toets naar het volgende item gaat.


<img width="1440" alt="lighthouse test" src="https://github.com/user-attachments/assets/b3c92635-bb30-4da5-a93f-8926db809a0a">



