# Práctica: mis primeros pasos en JavaScript

En esta carpeta están los scripts sueltos con los que aprendí, paso a paso, hasta llegar
al proyecto final ([`../repo-finder`](../repo-finder)). No son un entregable: son mi
"cuaderno de ejercicios". Los dejo aquí para mostrar el camino.

El orden en que los hice cuenta una historia: desde imprimir un saludo, hasta leer
datos reales de internet, manejar errores y separar el código en piezas.

## Los archivos, en orden

### 1. `hello.js`: lo más básico
Una función que recibe un nombre y devuelve un saludo.
**Aprendí:** qué es una función, cómo recibe un parámetro y por qué `return` y
`console.log` son cosas distintas (uno devuelve, el otro imprime).

### 2. `user.js`: mi primera llamada a internet
Consulta la API de GitHub para **un** usuario y muestra su nombre, número de
repos, empresa y ubicación.
**Aprendí:** `fetch` para pedir datos, `await` para esperar la respuesta y
`.json()` para convertirla en algo utilizable. La respuesta era **un objeto**, así que
accedí a sus campos con punto (`data.name`).

### 3. `repos.js`: de un objeto a una lista
Pido los repositorios de un usuario. Aquí la respuesta ya no es un objeto: es un
**arreglo** de objetos.
**Aprendí:** a recorrer una lista con `for...of`, a usar `.length` para contar, y
empecé a agregar `try/catch` + `response.ok` para que un usuario inexistente
devolviera un `404` limpio en vez de romper el programa.

### 4. `repos2.js`: funciones que colaboran
La versión más avanzada antes del entregable. Separé el código en `fetchRepos`
(trae los datos) y `displayRepos` (los muestra), con un `main` que las coordina sobre
una lista de varios usuarios.
**Aprendí:** la regla clave de `async`: una función es `async` solo si tiene que
**esperar algo de afuera**. `fetchRepos` espera a internet → `async`;
`displayRepos` solo usa datos que ya tiene → no necesita `async`. Esa idea es la
base del proyecto final.

## Nota
Estos scripts tienen experimentos, comentarios largos e incluso usuarios de prueba
inventados a propósito (para ver cómo se manejan los errores). Eso es normal en la
práctica. La versión limpia y presentable de todo esto vive en
[`../repo-finder`](../repo-finder).
