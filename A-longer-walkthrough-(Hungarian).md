A ds-bean és a lombok-ds projekt párosa alapját képezi sok speciális funkcionalitásnak, amely több Doctusoft-on belüli keretrendszer és technika alapját adja.

A funkciók sorrendben kb:
* Property literal-ok
* Method literal-ok
* ObservableProperty-k
* Binding-ok
* ObservableList
* ListBindingListener és egyéb binding segédosztályok.

Na de nézzük sorjában:

# Property Literal-ok
Literal-nak olyan valamit nevezünk Javában, amit csak úgy leírunk, és egyből egy értéket képvisel, ilyenek pl a leírt számok, a String-ek, a true és false. És ilyenek vannak osztályokhoz is, pl
```java
Class<String> stringClass = String.class;
log.info(stringClass.getName());  // java.lang.String
```
A [Java Reflection API](http://tutorials.jenkov.com/java-reflection/index.html) tud futás időben információt adni nekük osztályokról, azok mezőiről, metódusairól, annotációiról, stb. Literalként viszont csak osztályokat tudunk hivatkozni. GWT-ben pedig egyébként nem elérhető a Java Reflection.

Azt tehát le tudom írni, hogy "PersonEntity.class", azt viszont nem tudom leírni, hogy "PersonEntity.nameProperty"  úgy, hogy az a [Field](http://docs.oracle.com/javase/7/docs/api/java/lang/reflect/Field.html) leíróra adjon hivatkozást.

Ilyesmi literalokat a Hibernate Criteria API is egy APT alapú metamodell generáló eszközzel generál az entitásokhoz. Mi a saját megoldásunkhoz akkor folyamodtunk, amikor a DS Commons Persistence 3-mas verzióját dolgoztuk ki.

A [Property](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean/src/main/java/com/doctusoft/bean/Property.java) interfész kb azt adja, amit a ```java.lang.reflect.Field``` is, csak kicsit a saját szánk íze szerint, másrészt a miénk GWT-ben is működik. Egyrészt fontos, hogy van két típusparamétere: az osztály amin van, és a típus amilyen típusú a property. Ezen osztályokat Class objektumként is vissza tudja adni, tehát futásidőben is fel tudjuk használni. Ezenkívül vissza tudja adni a mező nevét, és képes értéket beállítani és lekérdezni egy adott objektumról (amelynek a típusa ellenőrzött).

A legelső felhasználása típusbiztos query írás volt, pl:
```
   datastore.query(Person.class).filterAttribute(Person_._email).valueEquals("test@example.com");
```
Ennek az írásmódnak két fontos előnye van:
* Ha a Person entitásra query-zünk, akkor nem írhatunk be véletlenül olyan mezőt, ami a person entitáson nincs, nem gépelhetjük el a nevét, hiszen egyrészt code completionnel írjuk be egyébként is, másrészt az Eclipse azonnal fordítási hibát jelez, ha valamit elírtunk, vagy véletlenül egy másik entitásra vonatkozó leírót tettünk ide.
* a valueEquals hívásnak paraméterül csak olyan típusú értéket adhatunk, amely a Person_._email leíróban megkötött, jelen esetben pl String. Így még ezt sem írhatjuk el véletlenül.