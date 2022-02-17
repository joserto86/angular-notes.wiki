# RxJS

RxJs es el port a JavaScript de la librería Reactive Extensions que ha sido portada a numerosos lenguajes de programación y que toma lo mejor de fuentes tan diversas como la programación funcional, el patrón Observer o el patrón iterador.

**¿Qué es la programación reactiva?**
La programación Reactiva es programación orientada al manejo de streams de datos asíncronos y la propagación del cambio. Está es un poco la frase standard, pero nos deja un poco fríos al leerla, así que vamos a tratar de explicarlo con un poquito más de detalle.

### RxJS

* Subscribe
  * Emits items 

* Pipe a través de un conjunto de de operadores

* Observer
  * next()
  * error()
  * complete()

* Unsubscribe

En angular no es habitual crear Observables mediante el operador `new`, en cambio nos encontraremos estas maneras de declarar obsevables:

```angularjs
const customStream = of('var1', 'var2'); 
//equivale a:

const customStream = new Observable(custom => {
    custom.next('var1');
    custom.next('var2');
    custom.complete();
});


const customStream = from(['var1', 'var2']) //crea un Observable desde un array o cualquier otra estructura

```

## of vs from

Si pasamos un array a cualquiera de las dos funciones, `of(array)` emitirá un sólo elemento (el array), en cambio, `from(array)` emitirá tantos como elementos tenga el array.

Por tanto:

```angularjs
of(...array) // equivale a:
from(array)





