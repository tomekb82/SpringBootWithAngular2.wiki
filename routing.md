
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
