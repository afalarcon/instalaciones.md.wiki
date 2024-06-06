## Pipes

[Url Pipes](https://v17.angular.io/api?query=pipe)

1. Todos los Pipes de Angulas a la fecha
  1. Uppercase
  2. Lowercase
  3. TitleCase
  4. Date
  5. Decimal
  6. Currency
  7. Percent
  8. i18nSelect
  9. i18Plural
 10. KeyValue
 11. Json
 12. Async

2. PrimeNG
3. Módulo especializado para módulos de PrimeNG

PrimeNG es un paquete de componentes estilizados que contienen funcionalidades basadas en Angular para crear aplicaciones elegantes, hermosas y funcionales rápidamente.

Recueren que PrimeNG no es el único, hay muchos pero la mayoria funcionan de formas similares, importando módulos, por eso mi objetivo de entrenarlos bastante bien con el manejo de módulos en todo momento para que nos familiaricemos con esta métodologia.

## Paginas PrimeNG

[PrimeNG](https://primeng.org/)

- Instalación de PrimeFlex, libreria de clases
clases helper no estan instaladas 

### Implementar Idiomas 
debemos indicarle a Angular que idiomas vamos a implementar

configuración del local en app.module.ts

import "nombre" from '@angular/common/locales/(incluir el lenguaje)';

funcion registerLocaleData

import { registerLocaleData } from '@angular/common';

si queremos cambiar el lenguaje de manera global, lo realizamos en el app.module.ts en la seccion de provaiders e inyectamos mediante este codigo 

providers: [
{
provide: LOCALE_ID, useValue: 'el lenguaje que requiera'
}
]
Nota: LOCALE_ID se importa en angularCore "import { LOCALE_ID, NgModule } from '@angular/core';"


## Custom Pipes
Sección 12 del curso


## Comando para crear archivo pipes con CLI

- ng g pipe ruta --flat --skip-tests
