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

# USAR ESTILOS SCOPE TAILWIND

- para poder trabajar estilos tailwind en scope necesitamos ` @reference` o `@import `

```
<style>
    @reference '../../styles/global.css';
    @import '../../styles/global.css';
    a{
        @apply hover:underline text-blue-500;
    }

</style>
```
