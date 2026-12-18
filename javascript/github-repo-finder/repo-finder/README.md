# Buscador de repositorios de GitHub

Una pequeña herramienta en Node.js que consulta la API pública de GitHub y lista desde la terminal los repositorios de uno o varios usuarios.

Es mi primer proyecto pensado como una **"tool" para un agente de IA**: una pieza con una sola responsabilidad clara (traer datos) que más adelante se podría conectar a un agente.

## Qué hace

Dada una lista de usuarios de GitHub, imprime sus repositorios públicos con nombre, lenguaje, estrellas, descripción y URL:

```
dvargas-ai has 4 repositories:
  - ds-playground [null] ⭐0
    Data Science & AI learning playground
    https://github.com/dvargas-ai/ds-playground
  - pitch-coach-prototype [HTML] ⭐0
    Design Thinking prototype for pitch coaching
    https://github.com/dvargas-ai/pitch-coach-prototype
```

## Cómo ejecutarlo

Necesitas [Node.js](https://nodejs.org) versión 18 o superior (ya trae `fetch` incluido).

```bash
cd repo-finder
node index.js
# o con npm:
npm start
```

Para buscar otros usuarios, edita la lista `users` dentro de `index.js`.

## Tecnologías

- Node.js (v18+)
- `fetch` + `async/await` para consumir la API
- Módulos CommonJS (`module.exports` / `require`)

## Cómo está organizado

El proyecto separa **traer los datos** de **mostrar los datos**. Esa separación es la idea central:

| Archivo | Responsabilidad |
|---|---|
| `github.js` | La herramienta: consulta la API de GitHub y devuelve los repos. No imprime nada. |
| `index.js` | El orquestador: pide los datos y se los pasa a la función que los muestra. |
| `package.json` | Metadatos del proyecto y versión mínima de Node.js requerida. |

## Lo que aprendí

- **`async` / `await`:** una función solo necesita ser `async` si por dentro tiene que esperar algo de afuera (como internet). Por eso `fetchRepos` es `async` pero `displayRepos` no: la primera espera a la API y la segunda solo trabaja con datos que ya tiene en mano.
- **Manejo de errores:** con `try/catch` y `response.ok` el programa no se cae si un usuario no existe (404) o si falla la red. En vez de explotar, devuelve una lista vacía y sigue.
- **Módulos:** `module.exports` en `github.js` y `require("./github.js")` en `index.js` permiten separar el código en archivos. El `./` es clave: indica que es un archivo propio y no un paquete de npm.
- **Separación de responsabilidades:** que cada función haga una sola cosa hace que el código sea más fácil de leer, probar y reutilizar.
- **Constantes:** sacar la URL base de la API a `BASE_URL` y usar plantillas de texto `` `${BASE_URL}/${user}/repos` `` en vez de concatenar cadenas.
