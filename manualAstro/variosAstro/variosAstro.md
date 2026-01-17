# ESLINT

[// eslint-disable-next-line no-console]: #
[/* eslint-disable no-alert */]: #
[/* eslint-enable no-alert */]: #

# COMANDOS TERMINAL

npm run dev ( ver en dessarrolo)
npm run build ( hacer los cambios en `/dist` o crearla)
npm run preview ( ver como quedaria en produccion (haber creado antes la `/dist`))

# ABREVIATURAS

1. crear ScriptComponent dentro de "src\components\Navbar.astro": component + TAB
2. si ponemos en archivo ` .flex.flex-row` + tab . Se crea div con esas classes de tailwind
3. github repositorio cambiar ` .com  x  .dev` abrir VS nube

# VOLVER PAGINA ANTERIOR

1. ademas en `src\pages\pokemons\[name].astro` add:

- volver pagina anterior: `onclick="history.back()"`

`<button onclick="history.back()" class="text-blue-500 hover:underline ml-4">regresar</button> `

# EXPLICACION CCILOS DE CARGA

(cicloTrabaosViewTransitionJS)[https://docs.astro.build/en/guides/view-transitions/#lifecycle-events]

```
// antes de que la pagina empiece a cargar (loading o snipper)
    document.addEventListener('astro:before-preparation',()=>{console.log('astro:before-preparation')})
    //
    document.addEventListener('astro:after-preparation',()=>{console.log('astro:after-preparation')})

    document.addEventListener('astro:before-swap',()=>{console.log('astro:before-swap')})
    //
    document.addEventListener('astro:after-swap',()=>{console.log('astro:after-swap')})
    // despues de que la pagina se cargo
    document.addEventListener('astro:page-load',()=>{console.log('hola')})
```

# PATH ALIAS

(pathAlias)[https://docs.astro.build/en/guides/imports/#aliases]

0. modificar `tsconfig.json`:

- declara la base en el root. `"baseUrl": ".", `
- se crea ruta especifica:

```
"paths": {
      "@components/*": ["./src/components/*"],
```

- archivo:

```
...,
 "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@components/*": ["./src/components/*"],
      "@interfaces/*": ["./src/interfaces/*"],
      "@layouts/*": ["./src/layouts/*"]
    }
  }
```

1. ejemplos:

```
import **** from '../../compoenets/pokemon/PokemonCard.astro'
import **** from 'src/compoenets/pokemon/PokemonCard.astro'
import **** from '@components/pokemon/PokemonCard.astro'
import Button from '@interfaces/controls/Button.astro';
import logoUrl from '@layouts/logo.png?url';
```
