
- angular-cli

```
ng new nazwa_projektu

npm install

ng serve
```

- instalacja bootstrapa

```
npm install --save boostrapxxxx
```

- powiązanie z wartościami elementów (domyślne) oraz powiązanie z atrybutami elementów DOM

```
<input type="text" [attr.id]="test" [value]="person.name"
```

- podpinanie zdarzeń

```
[checked]="person.value" (keyup)="person.valu=$event.target.checked"
```

- modyfikacja stylów CSS

```
[style.background] = "person.color";
```

- mozna wygodnie zmieniac style, np. 

```
rozmiar=130;

.. [style.fontSize.%] = rozmiar; //mozna podac liczbe, jednostke mozna podac w atrybucie
```

- dynamiczne ustawianie klasy css

```
[class.moja-klasa] = "selected==person"
```


