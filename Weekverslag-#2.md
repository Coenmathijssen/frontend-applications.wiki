## Maandag - 28 okt
### Stijling en DOM-manipulatie
Deze dag ben ik voornamelijk bezig geweest met de stijling van de homepage. Met CSS heb ik de pagina gestijld en animaties aangebracht in elementen en knoppen. Ik heb bijvoorbeeld een CSS animatie gemaakt op de knoppen met een vullend ::after pseudo element. Daarnaast heb ik geprobeerd svg's elegant in te laden met vue-svg-loader. Hiermee ben ik dichtbij, maar ik heb dit nog niet helemaal werkend gekregen. Verder ben ik bezig geweest met het bereiken van de DOM in vue en console.log te kunnen gebruiken in vue. Dit laatste is gelukt, alleen getElementBy... Binnen Vue ben ik er nog niet helemaal achter gekomen hoe dat werkt. Vooral het bereiken van een class van een component terwijl deze in een ander component is geplaatst is een pijnpunt. Hier ga ik morgen mee verder om dit werkend te krijgen.

### Gastcollege
Deze gastspreker vertelde over het belang van een goede basis leggen met Vanilla Javascript. Hij is een ex-CMD student die ook de volledige tech-track heeft doorlopen. Hij maakt niet gebruik van frameworks als ZZP'er, maar vertelde dat het framework niet eens heel veel uitmaakt. Als je de basis kent, dan kan je elk framework wel oppakken. Ook vertelde hij dat frameworks komen en gaan, maar dat de Javascript kennis altijd van toepassing blijft.

## Dinsdag - 29 okt
### Vervolg DOM manipulatie
Dinsdag ben ik weer doorgegaan met het aanpassen van de DOM binnen Vue. Ik heb voor ogen om te zorgen dat als je scrolt, het menu van kleur veranderd. Om vervolgens weer terug te veranderen als je naar boven scrolt. Na lang proberen is het mij gelukt om dit aan te passen door middel van een toegevoegde class die weer weg wordt gehaald wanneer je bovenaan de pagina bent. Ik heb dit uitgebreid uitgewerkt in [DOM manipulatie](https://github.com/Coenmathijssen/frontend-applications/wiki/DOM-manipulatie)

### Peer review
De peer review kwam er aan en ik merkte dat ik nog geen readme had geschreven waarin het concept wordt uitgelegd, de SPARQL wordt beschreven, de installatie wordt uitgelegd, etc. Deze heb ik dinsdag zitten schrijven, om vervolgens te kunnen gebruiken in de peer review. Roy heeft dit vervolgens doorgelezen om feedback te geven. Hier kwamen een aantal nuttige dingen uit. Zoals de features die ik was vergeten of de query die ik niet goed heb uitgelegd. Deze ga ik aanpassen om vervolgens de issues te kunnen sluiten. 

### Gastcollege de Voorhoede
Ook kwamen er twee sprekers van de Voorhoede vertellen over hun werk. Hierbij maken ze vrijwel alleen nog maar gebruik van framework. We kregen uitleg over de verschillende frameworks en een inhoudelijk kijkje in een vue project. Ook werd het belang van optimaliseren benadrukt. In een wereld waarbij iedereen toegang heeft tot het internet wil je als developer zorgen dat ook iemand met weinig internet jouw website kan laden. Hierbij kan een (goed geconfigureerd) framework en bijvoorbeeld een CDN helpen.

## Woensdag - 30 okt
### Filteren en sorteren
Vandaag ben ik de hele dag bezig geweest met het goed sorteren en filteren van de opgehaalde data. Hierbij was het mijn doel om de opgehaalde data met een filter aan te passen, om vervolgens live te laten veranderen op de website. Zodat er geen page refresh gedaan hoeft te worden en de data zo snel mogelijk wordt gefilterd. Daarnaast wou ik zorgen dat er alfabetisch gesorteerd kon worden. Dit is allemaal na een aantal pogingen gelukt. Een uitgebreide uitleg vind je hier: [Filteren en sorteren](https://github.com/Coenmathijssen/frontend-applications/wiki/Filteren-en-sorteren)

### SPARQL query aangepast.
Ik kwam erachter dat mijn query nog dubbele objecten ophaalde, namelijk in het Nederlands en in het Engels. Daarnaast kwam ik er ook achter dat de objecten nog niet allemaal uit Indonesië kwamen. Na een filter toe te hebben gevoegd op taal en de termmaster 'Indonesië' te hebben toegevoegd als vereiste, werkte dit wel.

## Donderdag - 31 okt
Donderdag was de dag waarbij ik alle losse eindjes aan elkaar moest knoppen. Zo heb ik de volgende dingen gedaan.

### Meer dingen modulair maken
Ik kwam erachter dat er nog nauwelijks dingen waren binnen mijn app die echt modulair zijn. De dingen die ik had, gaven data niet dynamisch door. Ik kon dus niet een component in een ander component hebben en daar de data in een ander component van aanpassen. Deze zat tot nu nog _vast_ in het component. Dit heb ik uitgezocht en ben er nu achter hoe dat exact werkt. Voor een uitwerking van het technische aspect, zie [DOM manipulatie](https://github.com/Coenmathijssen/frontend-applications/wiki/DOM-manipulatie)

### Sort reversen
Sort kunnen reversen met een waarde die van true naar false veranderd. Dus ik wou fixen dat wanneer al is gesorteerd op alfabetisch, dat met nog een klik de functie zou veranderen naar filteren op omgekeerd alfabetisch. Daarnaast een class die toggled zodat ik de stijling kan veranderen voor de twee verschillende sorteer-functies. Voor een uitwerking van beide, zie [Filteren en sorteren](https://github.com/Coenmathijssen/frontend-applications/wiki/Filteren-en-sorteren) en [DOM manipulatie](https://github.com/Coenmathijssen/frontend-applications/wiki/DOM-manipulatie)

### Wiki
De wiki liep ook nog best wat achter. Deze heb ik dus bijgewerkt en ik heb alle technische dingen nog beter apart uitgelegd.

### Website live gooien met Netlify, Heroku en Github Pages
Ik heb alle drie de platformen geprobeerd, waarvan eerste alle drie zonder succes. Bij GitHub Pages kreeg ik een lege html pagina te zien. Bij Heroku kreeg ik onverklaarbare foutmeldingen. Nadat ik het bijna had opgegeven met Netlify (door dezelfde redenen als Heroku), is het mij toch gelukt om de website live te krijgen. Ik heb een hoop foutmeldingen weggewerkt en het pad moest uiteindelijk toch net anders. 

### Anotaties maken, code opgeschoond en readme geüpdatet. 

## Vrijdag - 1 nov
### Presentaties