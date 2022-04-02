# RxJS

RxJs es el port a JavaScript de la librería Reactive Extensions que ha sido portada a numerosos lenguajes de programación y que toma lo mejor de fuentes tan diversas como la programación funcional, el patrón Observer o el patrón iterador.

**¿Qué es la programación reactiva?**
La programación Reactiva es programación orientada al manejo de streams de datos asíncronos y la propagación del cambio. Está es un poco la frase standard, pero nos deja un poco fríos al leerla, así que vamos a tratar de explicarlo con un poquito más de detalle.

### RxJS Terminología

* Subscribe
  * Emits items 

* Pipe a través de un conjunto de de operadores

* Observer
  * next()
  * error()
  * complete()

* Unsubscribe




En angular no es habitual crear Observables mediante el operador `new` con un constructor, en cambio nos encontraremos estas maneras de declarar obsevables:

```angularjs
const customStream = of('var1', 'var2');  //equivale a:

const customStream = new Observable(custom => {
    custom.next('var1');
    custom.next('var2');
    custom.complete();
});

const customStream = from(['var1', 'var2']) //crea un Observable desde un array o cualquier otra estructura

```

### of vs from

Si pasamos un array a cualquiera de las dos funciones, `of(array)` emitirá un sólo elemento (el array), en cambio, `from(array)` emitirá tantos como elementos tenga el array.

Por tanto:

```angularjs
of(...array) // equivale a:
from(array)
```

### Resumen


* Observable: Cualquier stream de datos 
* Observer: Objeto que que observa el stream, con los métodos ya comentados (`next(), error(), complete()`)
* Subcriber: Observer que puede desuscribir `unsubscribe`
* Subscription: Represa la ejecución de un Observable, mediante el método `subcribe()` el Observable retorna un Subcription



## Operators:

Los operadores son funciones que se usan para transformar y manipular los elementos de un Observable. Podemos aplicar estos operadores utiizando el método `pipe()`:

```angular2html
of(2, 4, 6)
    .pipe(
        map(item => item * 2),
        tap(item => console.log(item)),
        take(2)
    ).subscribe(console.log);
```  

Hay multitud de operadores, se pueden ver todos en el sitio oficial de [RxJS](https://rxjs.dev/) en el siguiente [enlace ](https://rxjs.dev/guide/operators). Además hay una funcionalidad muy útil que permite al desarrollador que operador utilizar de acuerdo a sus necesidades: ([Operator Decision Tree](https://rxjs.dev/operator-decision-tree))

Estos son algunos de los mas usados:

* **map:** Se utiliza para transformar la información de cada uno de los elementos del Observable y crea un stream de salida. Si se define un error dentro del operador, se dejan de emitir el resto de elementos del observable, y no se ejecuta el método `complete` del Observable

```
of(2, 4, 6)
    .pipe(
        map(item => item * 2),
        map(item => {
            if (item === 0) {
                throw new Error('zero detected')
            }
        })
    ).subscribe(console.log)  

```

* **tap:** Se utiliza para debug, ejecuta una función sobre el stream sin modificarlo.
* **take** Emite un numero concreto de elementos del stream, concreatemente es un operador para filtrar elementos.
* **catchError** Captura cualquier error ocurrido en un Observable, se utiliza para capturar y relanzar el error o remplazar el error dentro del Oservable para continuar la ejecución tras el error ocurrido.

### Async pipe:

``` 
products$ | async
```
Se suscribe al al Observable cuando el componente es inicializado y retorna cada uno de los elementos emitidos por el Observable sin necesidad de suscribirse. Automáticamente se desuscribe cuando el componente es destruido.


## Handling Errors:

Existen dos estrategias principales para el manejo de errores en RxJS

- **Catch and Replace:**

    `catchError(this.handleError)`
    Esta estrategia consiste en capturar el error en el Observable y reemplazarlo por un nuevo Observable.

```
return this.http.get<Item[]>(this.itemUrl)
    .pipe(
        catchError(err => {
            console.log(err);
            return of([{id: 1, itemName: 'item1'},
                       {id: 1, itemName: 'item1'}]);
        });
    )

```


- **Catch and Rethrow**

```
return this.http.get<Item[]>(this.itemUrl)
    .pipe(
        catchError(err => {
            console.log(err);
            throw Error('Could not retrieve');
        });
    )
```

## Map Operator:

Como hemos visto mas arriba se utiliza para transformar la información. A continuación se explican algunas estrategias para transformar el resultado de una petición Http en la que se obtiene un array de elementos "empaquetado"

Estrategias:

- Mapping del Array emitido:

```
products$ = this.http.get<Product[]>(this.productsUrl)
    .pipe(
        map(products => products),
        catchError(this.handleError)
    )
```

- Mapping del Array de elementos

```
products$ = this.http.get<Product[]>(this.productsUrl)
    .pipe(
        map(products => 
           products.map(product => product.price ? product.price * 1.5 : 0)
        ),
        catchError(this.handleError)
    )
```

- Transformar el Array de elementos.

```
products$ = this.http.get<Product[]>(this.productsUrl)
    .pipe(
        map(products => 
           products.map(product => ({
               id: product.id,
               productName: product.productName,
               productCode: product.productCode,
               description: product.description,
               price: product.price * 1.5
           } as Product))
        ),
        catchError(this.handleError)
    )

// se puede simplificar de la siguiente manera con el operador '...'

products$ = this.http.get<Product[]>(this.productsUrl)
    .pipe(
        map(products => 
           products.map(product => ({
               ...product,
               price: product.price * 1.5
           } as Product))
        ),
        catchError(this.handleError)
    )

```

## Combinando distintas fuentes de datos:

- `combineLatest(a$, b$, c$)`: Obtendrá como resultado un observable con el último de los valores emitidos de cada uno de los observables. No se emitirá información alguna hasta que los observables introducidos como parámetros emitan al menos un valor.

- `forkJoin([a$, b$, c$])`: Sólo tendrá en cuenta el último valor emitido por cada uno de los observables.

- `withLatestFrom()` : Sólo emitirá cuando el array fuente emita, combina un array fuente con los observables pasados como parámetro.
Al igual que `combineLatest` no se emitirá información alguna hasta que alguno de los obsevables implicados emita algún valor

```
source$.pipe(withLatestFrom(b$, c$))
```

- `filter()`: Se utiliza para filtrar la información de acuerdo a algún criterio. Es un operador de transformación

```
filter(item => item === 'filtro')
```

## Subject:

Es un tipo especial de Observable que implementa la interfaz Observer

```
private categorySelectedSubject = new Subject<number>();
categorySelectedAction$ = this.categorySelectedSubject.asObservable();

onSelected(categoryId: string): void {
  this.categorySelectedSubject.next(+categoryId);
}

products$ = combineLatest([
  this.productService.productsWithCategory$,
  this.categorySelectedAction$
]).pipe(
    map(([products, selectedCategoryId]) => products.filter(...)
)
```

- StartWith('value'): Establece un valor por defecto, es un operador que combina un valor inicial con un Observable y retorna un Observable resultado de la operación.

- BehaviourSubject: Tipo especial de Subject que emite un valor inicial.

``` 
products$ = combineLatest([
  this.productService.productsWithCategory$,
  this.categorySelectedAction$.pipe(startWith(0))
.pipe(...)
//equivale a 

private categorySelectedSubject = new BehaviourSubject<number>(0);
```

`scan((acc, curr) => acc + curr)`: Es un operador de transformación que retorna un Observable. 

Se utiliza como un método acumulador, va sumando los valores del Observable. Se le puede especificar un valor inicial como parámetro, en caso de no hacerlo, el valor inicial será el primer elemento del observable.

Una vez el estado inicial está seteado, cuando un nuevo elemento es emitido, éste se emite en el Observable de salida.

`merge($a, $b, $c)`: Se usa para combinar secuencias del mismo tipo obteniendo como resultado un Observable con la mezcla de los parámetros de entrada. No es 'pipeable'

## Caching data

- `shareReplay(bufferSize)`: Toma como argumento opcional el número de elementos que se cachearan en el buffer y se replicarán.

- `share(config)`: Toma como argumento un objeto de configuración. Se utiliza para tener mayor control sobre share Observables que con el aterior.  

Refrescar cache:

```
private refresh = new BehaviourSubject<void>(undefined);

products$ = this.refresh
    .pipe(
        mergeMap(() => this.http.get<Product[]>(this.url)
           .pipe(
              catchError(this.handleError)
           )
    ));
```

## Input Observables to Output Observables métodos:

- `concatMap()`
- `mergeMap()`
- `switchMap()`

