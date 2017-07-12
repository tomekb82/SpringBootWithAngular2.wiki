## ogólne 

- wydzielamy kod HTML do osobnych komponentów aby uporządkowac kod

- mozna uzywac dowolnych selektorow na utworzonych komponentach

## izolowanie stylów CSS 

- określa jak maja być przekazywane/izolowane style CSS miedzy komponentami

```
encapsulation: ViewEncapsulation.None/Emulated/Native
```

## przekazywanie danych do innych komponentów

```
inputs: [
'title'
'content'
],
````


lub bardziej elegancko - przy uzyciu dekoratora @Input

```
import {...,Input} from '@angular/core';

@Input 
title = ''
```

```
<component [title]="wartosc" ></component>
```

## nasłuchiwanie zdarzeń w komponentach - odbieranie zdarzeń i informacji z komponentu

- @Output - przekazywanie zdarzeń do góry, do innych komponentów


```
import {..., Output, EventEmitter} from '@angular2/core';

@Ouput("selected")
onSelected = new EventEmitter();

select(person){
  this.onSelected.emit(person);
}
```



## dodawanie treści w naszych komponentach (projekcja)

```
<component ... >

  <p> dddd </p>
</component>
```

- w komponencie określamy gdzie ma coś dodać , zagnieżdżamy komponenty w innych

```
<ng-content></ng-content>
```


## kopiowanie obiektów

- w przypadku błędów z referencjami obiektów

```
Object.assign({}, person)
```

- w przypadku tworzenia i edycji elementów na formularzu należy korzystać/pracować na kopii obiektu