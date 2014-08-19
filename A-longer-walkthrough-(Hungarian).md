A ds-bean és a lombok-ds projekt párosa alapját képezi sok speciális funkcionalitásnak, amely több Doctusoft-on belüli keretrendszer és technika alapját adja.

A funkciók sorrendben kb:
* Property literal-ok
* Method literal-ok
* ObservableProperty-k
* Binding-ok
* ObservableList
* ListBindingListener és egyéb binding segédosztályok.

Na de nézzük sorjában:

## Property Literal-ok
Literal-nak olyan valamit nevezünk Javában, amit csak úgy leírunk, és egyből egy értéket képvisel, ilyenek pl a leírt számok, a String-ek, a true és false. És ilyenek vannak osztályokhoz is, pl
```java
Class<String> stringClass = String.class;
log.info(stringClass.getName());  // java.lang.String
```
A [Java Reflection API](http://tutorials.jenkov.com/java-reflection/index.html) tud futás időben információt adni nekük osztályokról, azok mezőiről, metódusairól, annotációiról, stb. Literalként viszont csak osztályokat tudunk hivatkozni. GWT-ben pedig egyébként nem elérhető a Java Reflection.

Azt tehát le tudom írni, hogy "PersonEntity.class", azt viszont nem tudom leírni, hogy "PersonEntity.nameProperty"  úgy, hogy az a [Field](http://docs.oracle.com/javase/7/docs/api/java/lang/reflect/Field.html) leíróra adjon hivatkozást.

Ilyesmi literalokat a Hibernate Criteria API is egy APT alapú metamodell generáló eszközzel generál az entitásokhoz. Mi a saját megoldásunkhoz akkor folyamodtunk, amikor a DS Commons Persistence 3-mas verzióját dolgoztuk ki.