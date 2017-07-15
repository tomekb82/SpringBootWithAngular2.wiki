- nie musimy mówić programowi/komponentm co ma się dziać/ co maj robić, odwracamy kontrolę: to komponenty nasłuchują na naszych danych, komponenty same reagują na nasze zmiany

- angular2 i jego mechanizmy  jest zbudownany w oparciu o strumienie reaktywne

- dane z jednego komponentu (np. z formularza) mogą zostać przekazane do innego komponentu/komponentów, który tego potrzebuje/ą

 - komponenty nie muszą pytać o dane

- strumienie są bezstanowe, nie przechowuja stanu
mozemy przechowac stan w zmiennej o dolaczyc watosc do strumienia jako domyslna (startsWith)


- www: reactivex.io

## Subject

- obiekt jest obserwwalny jak rowniez pozwala publikowac jakies wartosci

- jezeli chcemy zmienic strumien na tylko do odczytu (Observable):

```
subject = new Subject()
Observable.from(this.subject);
```


## wazniejsze operatory

- filter

- map

## pipes

-  strumien mozna renderowac bezposrednio na widoku (nie trzeba sie subskrybowac)

```
strumien | async
```

## reaktywne formularze

```
import {ReactiveFormsModule} from '@angular/forms'
``` 

```
<form [formGroup]="searchForm" ...>
   <input type="text" formControlName="query"

```

```
searchForm
```