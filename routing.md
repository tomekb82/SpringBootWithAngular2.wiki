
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
### przekierowania

```
{path:'', redirectTo:'sciezka1', pathMatch:'full'},
{path:'sciezka1', component: Komponent1},

{path:'**', redirectTo:'sciezka1', pathMatch:'full'}, // dopasuj wszystko do sciezka1, gdy ktos pomyli adres (blad 404)
```


### routing modułów

- dobrze jest wydzielic plik routingu do oddzielnego pliku

- podroutingi definiujemy jako forChild() - przenosimy do osobnych plików

```
RouterModule.forChild(routesConfig)

```

- angular łączy routingi z poszczególnych modułów, wystarczy tylko w module dodac zależnosc do podroutingu


### history API

- routerLink zamiast href

```
routerLink = ""
```

dzięki temu nie ma przeladowania strony po zmianie linku, teraz to nie jest zwykly link

- ustawianie aktywnej klasy dla aktywnego linku menu

```
routerLinkActive="nazwaKlasy"
```

### parametryzowane ścieżki

```
{path:'sciezka1/:id', component: Komponent1},
```

```
import {AtivatedRoute}  from '@angular/router'

...
constructor(private activeRoute: ActivatedRoute){
}

ngOnInit(){
let id = this.activeRoute.snapshot.params['id'];
}
```

- dyrektywa routerLink pozwala dynamicznie tworzyć adresy (np.sklejac kilka urli i dodawac dynamicznie parametry)

```
[routerLink]="['/sciezka1', 'poDsciezka', zmienna.id]"
```
 w modułach nie trzeba podawac całej sciezki, wystarczy dokleic brakujacy fragment



### zagnieżdzony routing

- jeżeli na stronie potrzebujmey umieszczac inne podkomponenty i ładować je na podstawie idywidualnego podroutingu

```
{path: 'sciezka1', component: Komponent2,

  children : [
     {path: '', component: Komponent2} 
     {path: ':id', component: Komponent2}
  ]
  
  }
}
```

- <router-outlet> zagnieżdzamy w głownym komponencie

<router-outlet></router-outlet>


### reaktywny routing


- reaguje na nasze zmiany w aplikacji, bez potrzeby usuwania komponentów

this.activeRoute.params.subscribe(parasms => {

  let id = parseInt(params['id']);

});

### routing programowy

```
this.router.navigate(['playlist', zmienna.id, 'edit'])
```