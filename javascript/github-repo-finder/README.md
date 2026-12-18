# Fundamentos de JavaScript: construyendo una herramienta para GitHub

Un diario de aprendizaje donde documento mi camino con JavaScript desde cero, con el objetivo de entender cómo funcionan las **"tools" (herramientas) en los agentes de IA**: funciones pequeñas, con una sola responsabilidad, que un agente puede llamar cuando necesita datos.

> Una *tool* es, en esencia, una función con una responsabilidad clara (por ejemplo, "traer datos de internet") que un agente puede invocar cuando la necesita. Este proyecto construye justamente eso.

## Estructura

```
github-repo-finder/
├── repo-finder/      → EL ENTREGABLE: la herramienta pulida, lista para mostrar
│   ├── github.js         la herramienta que consulta la API de GitHub
│   ├── index.js          el orquestador que llama a la herramienta
│   ├── package.json      metadatos del proyecto + versión requerida de Node.js
│   └── README.md
│
└── practice/         → EL CAMINO: scripts sueltos de aprendizaje, en orden
    ├── hello.js          funciones básicas
    ├── user.js           primera llamada a una API
    ├── repos.js          listas y manejo de errores
    ├── repos2.js         funciones que colaboran
    └── README.md
```

## Por dónde empezar

- **¿Quieres ver el resultado final?** Entra a [`repo-finder/`](./repo-finder) y sigue su README.
- **¿Quieres ver cómo aprendí paso a paso?** Entra a [`practice/`](./practice).

## Conceptos que cubre

1. **Funciones:** parámetros, `return` frente a `console.log`.
2. **Asincronía:** `fetch`, `await` y `.json()` para trabajar con datos de internet.
3. **Datos:** la diferencia entre un objeto y un arreglo, y cómo recorrerlos con `for...of`.
4. **Robustez:** `try/catch` y `response.ok` para que el programa no se caiga si un usuario no existe o falla la red.
5. **Módulos:** separar el código en archivos con `module.exports` / `require`: traer los datos en un lugar y mostrarlos en otro.

## Requisitos

- [Node.js](https://nodejs.org) v18 o superior.
