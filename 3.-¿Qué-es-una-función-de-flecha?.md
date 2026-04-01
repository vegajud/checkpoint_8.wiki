Las Arrow functions o funciones de flecha son una forma corta y compacta de escribir las funciones tradicionales de Javascript. A grandes rasgos, se trata de eliminar la palabra function y añadir el texto ```=>``` antes de abrir las llaves.

![arrow](https://github.com/vegajud/checkpoint_8/blob/main/images/3_arrow.jpeg)

*Ejemplo:*
```
// Función tradicional
function sumar(a, b) {
  return a + b;
}

// Función de flecha equivalente
const sumar = (a, b) => a + b;
```

Las funciones de flecha hacen que el código sea mucho más legible y claro de escribir, mejorando la productividad a la hora de escribir nuestro código. También tienen las siguientes diferencias técnicas respecto a las funciones tradicionales:

**1. Sintaxis concisa**
<br>
Si solo hay una expresión, no necesitas return ni llaves {}.

**2. No tiene su propio this**
<br>
A diferencia de las funciones regulares, las funciones flecha no tienen su propio ```this```, lo heredan del contexto en el que fueron creadas.

**3. Funciones Anónimas**
<br>
Por lo general, se almacenan en variables para invocarse, ya que no tienen nombre por sí mismas.

**4. Ideal para funciones pequeñas**
<br>
Muy usadas en callbacks.

*Ejemplo:*
```
setTimeout(() => {
  console.log("Hola después de 2 segundos");
}, 2000);
```

*Resultado:*
```
Hola después de 2 segundos
```
