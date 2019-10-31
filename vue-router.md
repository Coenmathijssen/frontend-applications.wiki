Om te routen is er een extra [NPM package](https://www.npmjs.com/package/vue-router) nodig. Dit komt omdat het een node app is en regulier linken dus niet werkt. Daarnaast is juist de kracht van vue, dat componenten worden ingeladen als de gebruiker op een specifiek pad komt. Met vue routing kan dat. Wanneer je vue-router als devDependency installeert, wordt er automatisch een router map aangemaakt in je src map. Hier kijkt vue-router naar. Hierin heb ik een index.js aangemaakt om de vue-router te configureren. 

De volgende code heb ik gebruikt voor configuratie
```javascript
import Vue from 'vue'
import Router from 'vue-router'
import Todos from '@/components/Todos'
import HelloWorld from '@/components/HelloWorld'
import Data from '@/components/Data'

// Homepage
import Home from '@/components/Home'

Vue.use(Router)

export default new Router({
  routes: [
    {
      path: '/',
      name: 'Home',
      component: Home
    },
    {
      path: '/visualisations',
      name: 'Visualisations',
      components: {
        default: Data,
        HelloWorld: HelloWorld
      }
    },
    {
      path: '/about',
      name: 'About',
      props: true,
      component: Todos
    },
    {
      path: '/contact',
      name: 'Contact'
    }
  ]
})
```
Eigenlijk is het heel simpel. Eerst importeer je vue, de router en alle componenten die je wil gaan renderen. Vervolgens maak je een nieuwe router aan met een array met routes. Elke route is een object waarin je eerst het pad defineert. Wanneer er op dit pad wordt gegaan in de url, dan wordt het component geladen wat je daar aangeeft. Ook kan je props, een name en nog veel meer meegeven. Maar de basis is het pad en de componenten.

Vevolgens kun je met de tag <router-link> aangeven om welk pad je moet komen. Het bijbehorende component wordt vervolgens geladen. Deze router-link verandert gewoon naar een a in de browser.
```javascript
<router-link to="/contact">contact</router-link>
```
