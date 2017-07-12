- zawiera powiązane komponenty ściśle ze sobą współpracujących i powiązanych

```
ng g m mojModul
```

- importujemy moduł w głównym pliku aplikacji (app.module.ts)

- komponenty, które chce udostepniac na zewnatrz modulu, bo sa wykorzystywane poziom wyzej przez inne moduly dodajemy w modulach w sekcji exports

```
exports: [mojComponent]
```

