# STATIC SIDE GENERATED

0. modificaremos el archivo `src\pages\pokemons\[name].astro`:

   ### obtener datos

   - convertimos en asyncrono ` getStaticPaths`: ``export const getStaticPaths = (async() => { ```
   - obtenemos losa datos de la paginas: `const res = await fetch('https://pokeapi.co/api/v2/pokemon?limit=151'); `
   - visualizar datos y definirlos: `const {results} = await res.json() as PokemonListResponse `
   - obtenemos los resultados de los elementos del array:

   ```
     return results.map( ({name, url}) => ({
        params: { name },
        props: { name, url },
    }));
   ```

```

```
