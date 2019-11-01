Ik voel me heel comfortabel met sass en schrijf mijn css eigenlijk niet meer anders. Voor mij is het heel intuïtief om css te nesten. Daarnaast vind ik het heel handig om dingen als kleuren via variabelen te gebruiken en mixins te gebruiken. Daarom vond ik het wel waard om dit even goed te installeren. Hiervoor heb ik het NPM package  [sass-loader](https://www.npmjs.com/package/sass-loader) en [node-sass](https://www.npmjs.com/package/node-sass) geïnstalleerd als devDependency. Om dit te kunnen gebruiken binnen de componenten en de app.vue, dien je een vue.config.js aan te maken. Hierin moet je code plaatsen die zorgt dat de scss wordt omgeschreven naar regulier css.
```javascript
module: {
  loaders: [
    {
      test: /\.vue$/,
      loader: 'vue'
    },
    {
        test: /\.s[a|c]ss$/,
        loader: 'style!css!sass'
    }
  ]
  rules: [
      {
       test: /\.svg$/,
       loader: 'vue-svg-loader', // `vue-svg` for webpack 1.x
      },
    ]
}


vue: {
  loaders: {
    scss: 'style!css!sass'
  }
}
```

Daarna moet je de style tag goed instellen om de juiste lang.
```html 
<style lang="scss"> CSS content </style>
```