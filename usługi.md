
- uslugi przechowuja dane, logike biznesowa aplikacji, komponenty tylko renderowanie widoku i zarzadzanie zdarzeniami

- domyślnie są to singletony ,są współdzielone przez komponenty

- usługi są tworzone dopiero gdy są potrzebne (gdy załaduje się na stronie dany komponent, który ją wykorzystuje)


## generowanie uslugi

```
ng g s usluga
```

- z dekoratorem @Injectable()

## wstrzykiwanie usług do komponentów (DI): zalecane wstrzykiwanie bez @Inject oraz inicjalizacja w ngOnInit()

```
constructor(private mojService :MojService){

}

ngOnInit(){
   this.pole = this.mojService.getPole();
}

```

## dodanie dostawcy (wymagane) w komponencie

```
providers:[
 {provide:MojService, useClass:MojService}
]
```


## wstrzykiwanie danych z pliku

tworzymy plik ts:

```
exports dane = [];
```


w glownym module

```
import dane from "./nazwa_pliku";

...

providers:[
 {provide: "Nazwa", useValue: dane}
]
```

w serwisie - musimy wstrzykiwac przez @Inject bo brak typu dla pliku (a nie klasy)

```
constructor(@Inject('Nazwa') dane){
  this.dane = dane;
}
```

## fabryka pozwala modyfikowac dane

{provide: 'Nazwa', userFactory : () => {
  
   return dane;
}}


## izolowanie usług (dla różnych komponentów)

- definiujemy providery w konkrentych komponentach, a nie na poziomie modułu

- można tworzyć poziomy izolowanych usług

- jezeli wykorzystujesz kilka komponentów i chcesz aby nie wspóldzielily danych, mialy swoj osobny serwis,
to dodaj providers w swoim komponencie

