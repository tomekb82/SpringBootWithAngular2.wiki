
```
import {RouterModule, Router} from '@angular/router'


const routesConfig:Router = [
 {path:'', component: Komponent1},
 {path:'sciezka2', component: Komponent2}
];

const routerModule = RouterModule.forRoot(routesConfig, {
  enableTracing: true,
  useHash: true
});

@NgModule
imports:[
   routerModule
] 
```

- dyrektywa pod którą podstawiamy routing

```
<router-outlet> </router-outlet>
```
- przekierowania

```
{path:'', redirectTo:'sciezka1', pathMatch:'full'},
{path:'sciezka1', component: Komponent1},

{path:'**', redirectTo:'sciezka1', pathMatch:'full'}, // dopasuj wszystko do sciezka1, gdy ktos pomyli adres (blad 404)
```