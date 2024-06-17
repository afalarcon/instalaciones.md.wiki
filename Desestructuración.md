## Desestructuración Básica de Arreglos
Si queremos extraer datos de un arreglo, es bastante sencillo usando la sintaxis de desestructuración.

Tomando como referencia el primer ejemplo. En lugar de pasar por ese proceso repetitivo, haríamos esto:
<pre><code>
let introduccion = ["Hola", "Yo" , "soy", "Sarah"];;
let [saludo, pronombre] = introduccion;

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
</code></pre>

También podemos lo siguiente, y conseguir el mismo resultado:
<pre><code>
let [saludo, pronombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
</pre></code>

[Ver ejemplos y leer mas sobre este tema](https://www.freecodecamp.org/espanol/news/desestructuracion-de-arreglos-y-objetos-en-javascript/)

Tambien en el curso en los primeros videos se realizan varios ejercicios sobre este tema 
