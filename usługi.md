
- uslugi przechowuja dane, logike biznesowa aplikacji, komponenty tylko renderowanie widoku i zarzadzanie zdarzeniami

- generowanie uslugi

```
ng g s usluga
```

- z dekoratorem @Injectable()

- wstrzykiwanie usług do komponentów (DI): zalecane wstrzykiwanie bez @Inject oraz inicjalizacja w ngOnInit()

```
constructor(private mojService :MojService){

}

ngOnInit(){
   this.pole = this.mojService.getPole();
}

```

- dodanie dostawcy (wymagane) w komponencie

```
providers:[
 {provide:MojService, useClass:MojService}
]
```