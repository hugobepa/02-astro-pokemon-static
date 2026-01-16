(paginaDinamicas)[https://docs.astro.build/en/reference/errors/get-static-paths-required/]
(getStaticPaths())[https://docs.astro.build/en/reference/routing-reference/#getstaticpaths]

# PAGINAS DINAMICAS

## paginas dinamicas arg x URL

0. adaptamos componente para ir paginas `src\components\pokemons\PokemondCard.astro `:

   - pasamos de `div ` a ` a`
   - añadimos href a paginas dimanicas `` href={`/pokemons/${name}`} ``, mediate la prop `name`:

     ```
     <a
     href={`/pokemons/${name}`}
     class="rounded border flex flex-col justify-center items-center p-2">
         <img src={imageSrc} alt={name} />
         <span class="capitalize">{name}</span>
     </a>
     ```

1. creamos pagina dinamica, se `src\pages\pokemons\[name].astro`:

   - se crea con [valorRef]. astro para decir que es dinamica.
   - creamos `getStaticPaths` para pasar los `valorRef`
   - declaramos como propiedad el `valorRef` para llamarlo: `const { name } = Astro.params;`

```
---
import type { GetStaticPaths } from "astro";
import MainLayout from "../../layout/MainLayout.astro"

export const getStaticPaths = (() => {

    return [
        { params: { name: 'bulbasaur' } },
        { params: { name: 'charmander' } },
        { params: { name: 'squirtle' } },
    ];
}) satisfies GetStaticPaths;

const { name } = Astro.params;
---

<MainLayout title="algun pokemon">
    <h1 class="text-3xl capitalize">{name}</h1>

</MainLayout>
```

## props dinamicos
