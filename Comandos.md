## Comandos CMD

- Creación de un proyecto nuevo sin standalone, esto para que nos cree los routing directamente y el archivo module

<pre><code>
  - ng new nombreProyecto --standalone=false

</code></pre>
o de esta manera 
<pre><code>
 - ng new nombreProyecto --no-standalone
</code></pre>




## Comandos con CLI

-ng g c ruta y nombre --inline-style --skip-tests 
Ejemplo => 
<pre><code>
ng g c auth/pages/loginPage --inline-style --skip-tests
</code></pre>

- Crear un pipe
<pre><code>
ng g p heroes/pipes/heroImage --flat --skip-tests
</code></pre>


### Mediante CLI creamos la ruta y el módulo + archivo de rutas en una carpeta para segregar la información 

<pre><code>
  ng g m auth --routing
</code></pre>


### Crear un componente sin los archivos que estan en --
<pre><code>
ng g c auth/pages/registerPages --inline-style --skip-selector --skip-tests
</code></pre>

## Custom Label -> Directivas

