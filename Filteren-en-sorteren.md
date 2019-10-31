### Filter
Wanneer er wordt gefilterd op een bepaalde plaats (in dit geval Enggano), dan wordt er op die bijbehorende filter knop gedrukt. Deze knop voert vervolgens onderstaande functie af die ik in mijn methods heb neergezet.
```javascript
filterToEnggano() {
  let filteredData = []
  this.apiData.forEach(function (data) {
    if(data.placeName.value === "Enggano (eiland)"){
      filteredData.push(data)
    }
  })
  this.filteredData = filteredData
}
```
In deze functie is apiData de data die is opgehaald uit de dataBase en onveranderd blijft. De filterData gaat wel veranderen. Deze maak ik aan als een lege array. Vervolgens loop ik over elk item in de array. Hierbij kijk ik telkens of de plaatsnaam van het item overeenkomt met het eiland Enggano. Is dit het geval, dan push ik deze data in de nieuwe array filteredData. Vervolgens koppel ik deze array weer aan de filteredData in de data functie, zodat deze live wordt aangepast op de pagina.

### Sorteren
Bij sorteren heb ik een knop die een sorteerfunctie uitvoert. Belangrijk is dat deze reversed alfabetisch gaat sorteren als er nog een keer op wordt geklikt. Het moet dus bij elke klik togglen tussen verschillende functies. Dit heb ik opgelost door een element **whichSort** toe te voegen aan de data. Deze heb ik by default de property **false** gegeven. Vervolgens heb ik deze data gebind aan het element:
```html
<button ref="button" class="filter" v-on:click="alfabeticalSort" v-bind:class="{ active: whichSort }">{{ alfabetical }}</button>
```

Vervolgens heb ik de functie alfabeticalSort geschreven. Als de data van **whichSort** false is, dan wordt er gesorteerd op alfabetisch. Is de waarde true, dan wordt er reversed alfabetisch gesorteerd.
```javascript
alfabeticalSort() {
      this.whichSort = !this.whichSort
      let filteredData = this.filteredData
      if(this.whichSort === true) {
        filteredData.sort((a, b) => (a.placeName.value > b.placeName.value) ? 1 : -1)
        // https://stackoverflow.com/questions/37465289/how-to-set-timeout-in-a-vuejs-method/37465651
        // The textContent will be changed to the corresponding data. Here a timer is applied so the button can first grow larger before adding more text.
        setTimeout(function() {
        this.$refs.button.textContent = this.alfabeticalReversed
      }.bind(this), 500)
      // whichSort boolean will be switched when the function runs. If it's true, the array of filteredData will be sorted alfabetically, if it's false it will be sorted reversed alfabetically.
      } else {
        this.$refs.button.textContent = this.alfabetical
        console.log(this.alfabetical)
        filteredData.sort((a, b) => (a.placeName.value < b.placeName.value) ? 1 : -1)
      }
    }
```
Wanneer de functie wordt afgevuurd, wordt de boolean dus veranderd. Vervolgens sorteer ik de filteredData array op de twee verschillende manieren (afhankelijk van de boolean).