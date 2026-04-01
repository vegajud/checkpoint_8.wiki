En JavaScript existen varios tipos de bucles (o loops) que se utilizan para repetir bloques de código. Hay muchos diferentes tipos de bucles, pero esencialmente, todos hacen lo mismo: repiten una acción varias veces.

Existe la posibilidad de cometer un error creando el bucle y se convierta en un bucle infinito (una situación donde el programa se queda eternamente en bucle y nunca termina). Para evitarlo, siempre se debe comprobar que existe un ```incremento``` (o ``decremento```) y que en algún momento la condición va a ser falsa y se podrá salir del bucle.

![alt](https://github.com/vegajud/checkpoint_8/tree/main/images/1_loop.png)

![loop](images/1_loop.png)
[Fuente:LenguajeJS](https://lenguajejs.com/fundamentos/bucles-e-iteraciones/que-son/)

Se pueden clasificar principalmente en bucles clásicos y bucles modernos para iterar colecciones.

### 1. Bucles Tradicionales

**for**
<br>
Es el más clásico, útil cuando sabes cuántas veces quieres iterar, permitiendo control total sobre inicio, condición y paso.

*Ejemplo:*
```
// for (inicialización; condición; incremento)
for (let i = 0; i < 5; i++) {
  console.log("Valor de i:", i);
}
```

*Resultado:*
```
Valor de i: 0
Valor de i: 1
Valor de i: 2
Valor de i: 3
Valor de i: 4

Undefined
```
La sintaxis del bucle ```for``` es mucho más práctica porque te obliga a escribir la *inicialización*, la *condición* y el *incremento* antes del propio bucle, y eso ayuda a no olvidar estos tres puntos fundamentales, cosa que puede ocurrir en los bucles ```while```, causando un bucle infinito. Aunque también puede ocurrir en el bucle ```for```, suele ser menos habitual.

**while**
<br>
Ejecuta un bloque de código mientras una condición específica sea verdadera. La condición se evalúa antes de ejecutar el código.

*Ejemplo:*
```
let i = 0;  // Inicialización de la variable contador

// Condición: Mientras la variable contador sea menor de 5
while (i < 5) {
  console.log("Valor de i:", i);

  i = i + 1; // Incrementamos el valor de i
}
```

*Resultado:*
```
Valor de i: 0
Valor de i: 1
Valor de i: 2
Valor de i: 3
Valor de i: 4

5
```

**do...while**
<br>
Es una variación del bucle ```while```. La diferencia fundamental, a parte de variar un poco la sintaxis, es que este tipo de bucle siempre se ejecuta al menos una vez (ya que la condición se evalúa después de ejecutar el cuerpo del bucle), al contrario que el bucle ```while``` que en algún caso podría no ejecutarse nunca.

*Ejemplo:*
```
let i = 5;

do {
  console.log("Hola a todos");
  i = i + 1;
} while (i < 5);

console.log("Bucle finalizado");
```

*Resultado:*
```
Hola a todos
Bucle finalizado
```
En el ejemplo, en lugar de utilizar un ```while``` desde el principio junto a la condición, se escribe ```do```.
El ```while``` con la condición se traslada al final del bucle. En este caso el interior del bucle se realiza siempre, y sólo se analiza la condición al terminar el bucle, por lo que aunque no se cumpla, se va a realizar al menos una vez.

### 2. Bucles Modernos e Iteradores (ES6+)

En ES6 (ECMAScript 2015) y versiones posteriores, JavaScript introdujo formas más modernas y expresivas de iterar sobre datos. Esto incluye nuevos bucles y el concepto de iteradores e iterables.

**for...of**
<br>
Se utiliza para iterar sobre valores de objetos iterables, como arrays, strings, etc. Devuelve el valor de cada elemento directamente. Una ventaja frente al ```for``` clásico es que ```for...of``` ofrece un aspecto más limpio del código.

*Ejemplo:*
```
const arr = [10, 20, 30];

for (const value of arr) {
  console.log(value);
}
```

*Resultado:*
```
10
20
30
```

**for...in**
<br>
Se utiliza para iterar sobre las propiedades enumerables (claves) de un objeto. Aunque puede usarse en arrays, se recomienda for...of para ellos.

*Ejemplo:*
```
const objeto = {a: 1, b: 2, c: 3};
for (const propiedad in objeto) {
    console.log(propiedad + ": " + objeto[propiedad]);
}
```

*Resultado:*
```
a: 1
b: 2
c: 3
```
Es importante saber reconocer la diferencia entre ```for...of```(valores) y ```for...in```(propiedades/keys). El primero se utiliza con iterables (arrays, strings, maps, sets…), mientras que el segundo se usa principalmente con objetos.

```
// for...of → valores
for (const val of arr)

// for...in → claves (índices en arrays)
for (const key in arr)
```

**Métodos de arrays**
<br>
Aunque es un método de array existe ```forEach```, una forma muy común de iterar sobre arrays, recibiendo una función de callback para cada elemento.

*Ejemplo:*
```
[1, 2, 3].forEach(n => console.log(n));

```

*Resultado:*
```
1
2
3
```

Para finalizar, la siguiente tabla es un pequeño esquema sobre los bucles mencionados:
| **Tipo de bucle** | **Descripción** | 
|--------------|--------------|
| for      | Bucles clásicos por excelencia.      | 
| while       | Bucles simples.       | 
| do...while      | Bucles simples que se realizan siempre como mínimo una vez.      | 
| for...in      | Bucles sobre posiciones de un array.       | 
| for...of      | Bucles sobre elementos de un array.       | 
| métodos de arrays     | Bucles específicos sobre arrays.       | 