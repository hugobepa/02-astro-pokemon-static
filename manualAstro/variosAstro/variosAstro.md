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

2. github repositorio cambiar ` .com  x  .dev` abrir VS nube

# PATH ALIAS

(pathAlias)[https://docs.astro.build/en/guides/imports/#aliases]

0. modificar `tsconfig.json`:

- declara la base en el root. `"baseUrl": ".", `
- se crea ruta especifica:

```
"paths": {
      "@components/*": ["./src/components/*"],
```

0. archivo:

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
