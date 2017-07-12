## ogólne 

- wydzielamy kod HTML do osobnych komponentów aby uporządkowac kod

- mozna uzywac dowolnych selektorow na utworzonych komponentach

## izolowanie stylów CSS 

- określa jak maja być przekazywane/izolowane style CSS miedzy komponentami

```
encapsulation: ViewEncapsulation.None/Emulated/Native
```

## przekazywanie danych z /do innych komponentów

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

## nasłuchiwanie zdarzeń w komponentach


