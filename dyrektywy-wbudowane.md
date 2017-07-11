# ngClass

- umozliwia podpinanie kilku klas jednoczesnie

```
[ngClass] = "'klasa1': warunek1,'klasa2': warunek2"
```

# ngStyle

- umozliwia modyfikacje wielu wlasciwosci jednoczesnie

```
[ngStyle] = "{background:person.color, fontSize:'24px'}"
```

# wiązanie dwukierunkowe 

- wymaga FormsModule

```
[ngModel]= "person.name" (ngModelChange) = "person.name=$event"
```

lub krócej

```
[(ngModel)]= "person.name"
```

# ngIf

- pozwala ukrywać i pokazywać elementy na stronie


```
<template [ngIf] = "selected!=null">
....
</template>
```

mozna to zrobic na zwyklym divie uzywajac *ngIf odpindajacego go od drzewa DOM i przeksztalcajacego go w szablon

```
<div *ngIf="selected!=null"
```

# hidden

- w odroznieniu od ngIf nie usuwa elementu z drzewa DOM, tylko go ukrywa

```
[hidden] ="selected!=null"
```

- nie ma potrzeby zapisywania obiektow w kodzie js

- ukrywanie moze spowolnic powaznie aplikacje, zalecane jest usuwanie elementow ngIf
i zapamietywanie danych w js

# ngSwitch

- bardziej skompilikowana logika niz przy ngIf

```
<div [ngSwitch]="selected">

<div *ngSwitchCase="value">
...
<div *ngSwitchDefault>
...
```

# ngFor

- wyswietlanie listy elementow

ecma6:
```
for(let i in lista)
```

```
<tr *ngFor="person of persons" >
```