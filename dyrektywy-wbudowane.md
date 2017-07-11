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

```
[ngModel]= "person.name" (ngModelChange) = "person.name=$event"
```