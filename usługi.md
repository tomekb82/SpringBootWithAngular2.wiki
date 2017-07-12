
- uslugi przechowuja logike biznesowa aplikacji, komponenty tylko zarzadzanie zdarzeniami

- generowanie uslugi

```
ng g s usluga
```

- z dekoratorem @Injectable()

- wstrzykiwanie usług do komponentów

```
constructor(private mojService :MojService){

  this.pole = this.mojService.getPole();
}
```

- dodanie dostawcy (wymagane) w komponencie

```
providers:[
 {provide:MojService, useClass:MojService}
]
```