Antes de hablar de las diferencias, conviene conocer cada declaración por separado:

**var**
<br>
Es la palabra clave original utilizada para declarar variables en JavaScript, y ha existido desde que se introdujo el lenguaje por primera vez. También es la más flexible de las tres palabras clave, ya que permite declarar la misma variable varias veces y reasignarle valores.

Una de las desventajas de ```var``` es que el *ámbito de función* es global (global scope). Esto significa que una variable declarada con var está disponible en toda la función en la que se declara. Si se declara una variable dentro de un bloque o bucle, sigue estando disponible fuera de ese bloque o bucle, lo que puede dar lugar a resultados inesperados al intentar reutilizar nombres de variables o al trabajar con funciones anidadas.

*Ejemplo:*
```
var euros = 10;

function getEuros() {
  return euros;
}

console.log(euros);

```

*Resultado:*
```
10
```

**let**
<br>
Es una palabra clave relativamente nueva introducida en ES6 (sexta versión del estándar de JavaScript, lanzada en 2015 para modernizar el lenguaje). Se introdujo para resolver algunos de los problemas asociados con ```var```. La principal diferencia entre ```let``` y ```var``` es que ```let``` tiene *ámbito de bloque*. Esto significa que una variable declarada con ```let``` sólo está disponible dentro del bloque en el que se declara. Si se declara una variable dentro de un bloque o bucle, no estará disponible fuera de ese bloque o bucle.
<br>
Otra diferencia es que no se puede declarar la misma variable varias veces utilizando ```let```. Esto puede ayudar a prevenir conflictos de nombres y hacer el código más legible.

*Ejemplo:*
```
if (true) {
  let mensaje = "Hola";
  console.log(mensaje);
}

console.log(mensaje); // Dará error porque no existe fuera del bloque
```

*Resultado:*
```
Hola

Uncaught ReferenceError: mensaje is not defined
```

**const**
<br>
Es otra palabra clave introducida en ES6, y se utiliza para declarar constantes. Una constante es un valor que no puede ser reasignado una vez que ha sido declarado. Esto puede ser útil cuando se trabaja con valores que nunca deben cambiar, como las constantes matemáticas o las opciones de configuración. En pocas palabras, permite crear «compartimentos» similares a una variable, salvo que los valores que contiene no pueden ser modificados.

*Ejemplo:*
```
const persona = {
  nombre: "Ana",
  edad: 20
};

persona.edad = 21; // Pueden modificarse propiedades internas, pero no reasignar el objeto completo
console.log(persona);
```

*Resultado:*
```
nombre: 'Ana' 
edad: 21
```

Por lo tanto, en JavaScript, ```var```, ```let``` y ```const``` se usan para declarar variables, pero tienen diferencias clave en alcance (scope), reasignación y elevación (hoisting). ```var``` tiene alcance de función y es permisiva; ```let``` tiene alcance de bloque y permite reasignar valores; ```const``` también es de bloque pero no permite reasignar valor. Se recomienda usar ```const``` por defecto, ```let``` si la variable cambia y evitar ```var``` (es la palabra clave más flexible, pero también la más propensa a errores para declarar variables en JavaScript). 

![var_let_const](https://github.com/vegajud/checkpoint_8/blob/main/images/2_var-let-const.png)
[Fuente:constletvar](http://constletvar.com)