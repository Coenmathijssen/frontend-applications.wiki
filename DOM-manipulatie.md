Voor de DOM manipulatie heb ik twee manieren gebruikt. 

### DOM menubalk
Hierbij wou ik de DOM van een component bewerken terwijl deze geplaatst is in een ander component. De header is een apart component en wordt meegegeven aan de app.vue. Om deze vervolgens te bereiken, werkt de klassieke vorm van DOM manipulatie niet (class toevoegen en targetten). Want deze staat niet echt in de DOM. Om dit toch te kunnen doen. Moet je op het ingeladen component (de menubalk dus) een ref plaatsen. 
```html
<Header v-bind:menuItems="menuItems" ref="header"/>
```
Deze kan je gebruiken om de DOM te manipuleren.

Vervolgens heb ik de volgende functie geschreven om een class toe te voegen, die de menukleur onScroll verandert.
```javascript
onScroll() {
 if (document.documentElement.scrollTop >= 50) {
   this.$refs.header.$el.classList.add("white")
 } else if (document.documentElement.scrollTop < 50) {
     this.$refs.header.$el.classList.remove("white")
   }
 }
```
De documentElement heb je nodig om het document te bereiken en de properties te gebruiken. Als er dus meer dan 50px van de bovenkant is gescrolt, dan wordt de class 'white toegevoegd. Om de DOM van het element van de ref te gebruiken, moet er eerst nog een $el worden toegevoegd. Bij kleiner dan 50px wordt de class weer weggehaald. Hier ziet ook nog een transition overheen. 