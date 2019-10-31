Week van 14 oktober 

## Maandag 
De kickoff voor de tech track vond plaats in het Tropenmuseum in Amsterdam. Hier kregen wij van drie mensen een praatje over het vak, de case en wat we konden verwachten. Cindy Zalm en Peter Kraaijenveld zijn onze opdrachtgevers. Zij zijn werkzaam voor de 'stichting nationaal museum wereldculturen'. De opdracht werd door hun uitgelegd. Cindy zal de aankomende twee weken af en toe langskomen voor feedback en progressie omtrent de opdracht. Bij Peter kunnen we terecht voor vragen rondom de collectie en de tentoonstelling hiervan. Ivo Zandhuis is de expert rondom de database waar alle 500k objecten zijn opgeslagen. Hij gaf een introductie over de opzet van de database en de ondersteunende taal: SPARQL.

## Dinsdag
* Kennismaking gehad met de Tech Track. Rondleiding rond het Volkerenmuseum in Leiden. 
* Recap van blok TECH: npm, node, modules, server-side js & client-side js, etc. Ondanks dat ik dit vak heb gevolgd, heb ik mij de hele zomervakantie niet bezig gehouden met code. Deze recap was voor mij dus behoorlijk nuttig als start. 
* Het opzetten van Node, NPM en de terminal
* Keuze gemaakt voor een framework. Uiteindelijk gekozen voor het Vue framework. Ik heb hier al kort mee gewerkt tijdens mijn stage en was meteen enthousiast over hoe veelbelovend het kon zijn. Het is enorm light-weight en het nieuwste framework op de markt. Het maakt gebruik van object-oriented programming. De maker is een ex-Google medewerker en het framework is dus niet afhankelijk van een groot bedrijf. Het is open-source en heeft een aardige userbase die packages maken, vragen stellen en beantwoorden en tutorials geven. Ook de documentatie ziet er veelbelovend uit.
* Onderzoek naar het framework
1. Het framework maakt gebruik van object-oriented programming
2. Kleine learning curve vergeleken met andere frameworks
3. Enorm light-weight (niet groot)
4. Je hebt een compiler nodig om het te gebruiken (zoals webpack). Althans: het moet omgeschreven worden naar reguliere HTML, CSS en JS bestanden om in de browser weergegeven te kunnen worden.
5. Vue.js heeft een eigen linter waarbij de app al kapot gaat als er een spatie teveel is. Het is dus een behoorlijk strenge (maar dus ook goede) linter.
6. Door Vue.js te gebruiken, kunnen we functies uitvoeren en nieuwe data ophalen, zonder de betreffende pagina te hoeven herladen.
7. Makkelijk om modulaire code te schrijven.
8. Open-source en onafhankelijk van een groot bedrijf.

## Woensdag
* Bezig geweest met een concept bedenken. Ik heb een aantal concepten bedacht na het bekijken van de database:
![schetsen_Page_1](https://user-images.githubusercontent.com/43337909/67020097-f2a80300-f0fd-11e9-85d8-4b15223aaa74.jpg)

Uiteindelijk heb ik gekozen voor het volgende concept:

_Hoe Indonesië door de jaren heen omgaat met de levencyclus_

Dit is ruwweg op te delen in 4 thema's. Deze heb ik hieronder geschetst:
![schetsen_Page_2](https://user-images.githubusercontent.com/43337909/67020230-2be07300-f0fe-11e9-86ef-4cee14d23ab1.jpg)

Hoogstwaarschijnlijk ga ik alleen de fase rondom de dood uitwerken. Ik heb hier het meeste interesse in, omdat Indonesië op een totaal andere (en voor ons misschien wel bizarre) manier om gaat met de dood. Ik wil dit graag exploreren en denk dat ik dit goed kan doen met de database.

* Het verder ontdekken van het vue framework: hoe zijn HTML, CSS en JS opgebouwd, hoe render je componenten en wat is ongeveer de syntax van het framework.
* Beginnen met het ontdekken van queries met SPARQL

## Donderdag
* SPARQL querry geschreven die relevant is voor mijn onderwerp:

`PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT * WHERE {
 ?cho dc:title ?title .
 OPTIONAL { ?cho dc:description ?desc .}
 FILTER (CONTAINS (?title, "overlijden") OR
         CONTAINS (?title, "dood") OR
         CONTAINS (?desc, "overlijden") OR
         CONTAINS (?desc, "etc")
 )
}`

* Het creëren van routes via de vue-router package (officiële complexere routing van vue). Ontdekken hoe dit werkt en hoe ik verschillende componenten op verschillende pagina's kan laten zien.
* Het kiezen (en aanmaken) van fonts, een kleurpallet, een ruwe stylesheet. 
* Het maken en bewaren van verschillende assets (svg's) die ik kan gaan gebruiken voor de esthetiek van de website.
* Begin van de eerste echte pagina. Menubalk is nu af. 

## Vrijdag
Vandaag ben ik de hele dag bezig geweest met het inladen van data in een vue component. Ik heb hierbij het voorbeeld van Laurens gebruikt en deze omgeschreven zodat data wordt ingeladen. De data wordt nu vanuit de API ingeladen als JSON en ik kan nu alle properties ermee bereiken. Morgen ga ik deze verder stijlen.