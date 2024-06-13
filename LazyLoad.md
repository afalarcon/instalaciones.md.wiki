### Organizando rutas 
 pasos para implementarlo padre - hijos 

se configura llamando la función para importar en el routing principal 

<pre>
<code>
const routes: Routes = [
  {
    path: 'selector',
//lazyload
     loadChildren: ()=> import('./countries/countries.module').then( m=> m.CountriesModule),
  },
  {
    path: '**',
    redirectTo: 'selector'
  }
];
</code>
</pre>

una vez ya anidamos la info del padre con el hijo pasamos a configurar el ruteo del hijo de esta forma 

<pre>
<code>
const routes: Routes = [
{
  path:'',
  children: [
    { path:'page1', component: SelectorPageComponent},
    {path:'**', redirectTo:'page1'}
  ]
}

];
</code>
</pre>


