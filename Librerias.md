## Librerias


- PrimeNg
 - [Url Acceso](https://www.primefaces.org/)
- Angular Material
 - [Material](https://material.angular.io/components/categories) - No cuentacon helpers css se utiliza la libreria que sigue
 - Angular PrimeFlex [Libreria](https://primeflex.org/installation)


### Componnetes de Material module a incorporar de acuerdo a las necesidades
<pre>
<code>
import { NgModule } from '@angular/core';

import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';
import { MatChipsModule } from '@angular/material/chips';
import { MatDialogModule } from '@angular/material/dialog';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatIconModule } from '@angular/material/icon';
import { MatInputModule } from '@angular/material/input';
import { MatListModule } from '@angular/material/list';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatSelectModule } from '@angular/material/select';
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatToolbarModule } from '@angular/material/toolbar';

@NgModule({
  exports: [
    MatAutocompleteModule,
    MatButtonModule,
    MatCardModule,
    MatChipsModule,
    MatDialogModule,
    MatFormFieldModule,
    MatGridListModule,
    MatIconModule,
    MatInputModule,
    MatListModule,
    MatProgressSpinnerModule,
    MatSelectModule,
    MatSidenavModule,
    MatSnackBarModule,
    MatToolbarModule,
  ]
})
export class MaterialModule { }
</code>
</pre>
- Iconos de Matrial [icon](https://fonts.google.com/icons?hl=es-419)
- Temas de Material [temas](https://v6.material.angular.io/guide/theming)

## Jason Server

- [Libreria](https://www.npmjs.com/package/json-server)

Instalar en modo desarrollo no en el equipo solo para pruebas comando - npm install --save-dev json-server
