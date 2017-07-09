

1. http://start.spring.io/

utworz projekt WEB (dependency)

2. utworz w projekcie backend/spring boot projekt angular

$ ng new angularApp

3. zbuduj projekt angular

$ npm install

$ ng build 

4. przekopiuj binarki do katalogu backend

$ mv dist/* ../src/main/resources/static/

5. uruchom porjekt (backend + angular)

$ mvn spring-boot:run