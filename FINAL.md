

- json-server: przydatny serwer, szybki i wygodny do prototypowania

- reaktywny serwis z http

```
import {Http} from '@anuglar/http';
import {Subject, Observable} from 'rxjs';

...
constructor (private http:Http){
}

...
getObjects(){
  return this.http.get(this.url)
       .map(response => response.json())
	   .subscribe(objects => {
			this.objects = objects;
			this.objectsStream$.next(this.objects); // informujemy strumien o zmianach
	   })
}

objectsStream$ = new Subjects()'

getObjectsStream(){
  if(!this.objects.length){
    getObjects();// pobierz jesli nic nie mamy
  }
  return this.objectsStream$.startWith(this.objects); //zaladuj domyslnymi wartosciami na poczatek 
}
```