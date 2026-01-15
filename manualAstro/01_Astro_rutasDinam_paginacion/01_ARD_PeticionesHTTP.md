(pokemonApi)[https://pokeapi.co/]

# PETICIONES HTTP

0. copiar enlnace de pokemonApi: https://pokeapi.co/api/v2/pokemon/ditto
1. crear interface de dato a extraer ` src\interfaces\pokemon-list.response.ts`:

   - PM: hacer peticion en postman `https://pokeapi.co/api/v2/pokemon/ `
   - PM: copiar los resultados extraidos de la peticion
   - VS: selecionar archivo interface `src\interfaces\pokemon-list.response.ts`
   - VS: Command palette selecionar `paste json` , poner nombre de interface + enter
   - VS: aparecen tipos de valores + guardar

2. crear peticion de extracionde datos en `src\pages\index.astro `:

   - crear peticion de extracion datos: ` const resp= await fetch('https://pokeapi.co/api/v2/pokemon');`
   - extraer los datos: `const data = await resp.json()`
   - darles formato a los datos ` PokemonListResponse`:
     `const data = await resp.json() as PokemonListResponse; `

```
---
import type { PokemonListResponse } from '../interfaces/pokemon-list.response';
import Mainlayout from '../layout/MainLayout.astro'

const resp= await fetch('https://pokeapi.co/api/v2/pokemon');
const data = await resp.json() as PokemonListResponse;

console.log(JSON.stringify(data,null,2))

---
```

3. trabajar con los datos extraidos `src\pages\index.astro `:
   - extracion de data por array: `{data.results.map `

```
<Mainlayout title={title}>
	<h1>listado de pokemons</h1>
	<ul>
		{data.results.map((pokemon) => (
			<li>{pokemon.name}</li>
		))}
	</ul>
</Mainlayout>
```
