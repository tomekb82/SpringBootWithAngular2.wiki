- nie musimy mówić programowi/komponentm co ma się dziać/ co maj robić, odwracamy kontrolę: to komponenty nasłuchują na naszych danych, komponenty same reagują na nasze zmiany

- angular2 i jego mechanizmy  jest zbudownany w oparciu o strumienie reaktywne

- dane z jednego komponentu (np. z formularza) mogą zostać przekazane do innego komponentu/komponentów, który tego potrzebuje/ą

 - komponenty nie muszą pytać o dane

## Subject

- obiekt jest obserwwalny jak rowniez pozwala publikowac jakies wartosci

- jezeli chcemy zmienic strumien na tylko do odczytu (Observable):

```
subject = new Subject()
Observable.from(this.subject);
```