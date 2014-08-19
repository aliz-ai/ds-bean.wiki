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

## Használata
Miután a projekten és az Eclipse-ben beállítottuk megfelelően a lombok-ds-t és a ds-bean-apt-t, osztályainkon elkezdhetjük elhelyezni a ```@Property``` annotációkat:
```java
@Getter @Setter
public class Person {
    @Property
    private long id;

    @Property
    private String email;
}
```
Ennek hatására egy ```Person_``` osztály fog generálódni, amelyen elérhető lesz két statikus mező: ```Person_._id``` és ```Person_._name```. Ezek forrása elérhető, és viszonylag érthető is, bátran bele lehet nézni, adott esetben debuggolni is!

## Adatbázislekérdezések

A legelső felhasználása típusbiztos query írás volt, pl:
```
   datastore.query(Person.class)
      .filterAttribute(Person_._email)
         .valueEquals("test@example.com");
```
Ennek az írásmódnak két fontos előnye van:
* Ha a Person entitásra query-zünk, akkor nem írhatunk be véletlenül olyan mezőt, ami a person entitáson nincs, nem gépelhetjük el a nevét, hiszen egyrészt code completionnel írjuk be egyébként is, másrészt az Eclipse azonnal fordítási hibát jelez, ha valamit elírtunk, vagy véletlenül egy másik entitásra vonatkozó leírót tettünk ide.
* a valueEquals hívásnak paraméterül csak olyan típusú értéket adhatunk, amely a Person_._email leíróban megkötött, jelen esetben pl String. Így még ezt sem írhatjuk el véletlenül.

## Adatműveletek

Ha már egyszer vannak ilyen literaljaink, akkor igen hamar nagyon hasznos segítséget adnak más helyeken is. Vegyünk például egy olyan esetet, ahol egy entitáslistát szeretnénk átalakítani egy Map-be úgy, hogy id alapján le tudjuk kérni az entitáspéldányokat, mert például valami adatösszefésülő algoritmusban szükségünk van rá.

Két típus paraméterünk lesz, egyrészt a Bean maga, másrészt az id-jának a típusa IdType. Az egyik bemeneti paraméterünk egy Iterable<Bean>, a másik pedig az, hogy melyik property az id. Ettől elvárjuk, hogy a Bean-en legyen, és hogy IdType típusú legyen, tehát ```Property<Bean, IdType>``` típusú paramétert várunk. A visszatérési érték pedig egy ```Map<IdType, Bean>``` lesz. Lássuk:
```java
public static <Bean, IdType> Map<IdType, Bean> map(Iterable<Bean> beans,
                Property<Bean, IdType> idProperty) {
	Map<IdType, Bean> map = Maps.newHashMap();
	for (Bean bean : beans) {
		map.put(idProperty.getValue(bean), bean);
	}
	return map;
}
```
A mágia az ```idProperty.getValue(bean)```-nél történik. Az idProperty.getValue végül egy bean.getId()-t fog hívni nekünk, de a lényeg, hogy erről itt nem kell tudnunk - ez a metódusunk lehet általános.

Ha a mappelésnél nem elég egy property lekérése, hanem még valamit konvertálni, számolni is akarunk, akkor érdemes a Guavás [Maps.uniqueIndex](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/collect/Maps.html#uniqueIndex(java.lang.Iterable, com.google.common.base.Function)) -et használnunk.

Java 8-ban természetesen sokat egyszerűsödnek a dolgok, de addigis ilyen kis helper osztályokkal az eseteink nagy részét kényelmesen le tudjuk fedni, és a Java 8-ra átállás is egyszerűbb lesz.

A fenti függvényt egyébként a [Properties](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean/src/main/java/com/doctusoft/bean/Properties.java) utility gyűjtőoosztályon találjátok meg ```map``` néven.

# Method literalok
Hasonlóképpen hiányzik Javából a method literal lehetőség. A Java 8 closure hasonló funkcionalitást ad, de nem egészen ezt, de Java 8 egy ideig még amúgysem lesz App Engine - GWT összeállításban. Ezen literalokat elterjedten inkább csak a dsweb-ben használjuk, használatukra majd kitérünk ott. Röviden, a ```@MethodRef``` annotációt kell használnunk:
```java
public class MyPresenter {
    @MethodRef
    public void saveButtonClicked() {
        // TODO
    }
}
```
Ennek hatására a ```MyPresenter_``` leíróban lesz egy ```MyPresenter_.__saveButtonClicked```, amely szintén típusbiztosan tükrözi a metódust, és a típusbiztonság a paraméterekre is kiterjed, amit a dsweb-ben jól ki is használunk.

De most lépjünk tovább egy izgalmasabb témára.

# ObservableProperty-k
Elterjedt javascript alapú webes keretrendszerekben megtalálható automatikusan propagáló adatkötések ihlették a fent meglévő funkcionalitás további kiegészítését: mi lenne ha adott propertyk változásáról automatikusan értesülni tudnánk?

Hogy ez megtörténhessen, egy csomó mágiát végzünk a háttérben. Röviden annyi, hogy a lombok-ds kiegészíti az adott osztályokat minden fieldhez egy listener-eket listáját tartalmazó mezővel, és a mező setterében meghívja a listenereket is, a mező beállítása után.

Ha például ráírjuk a person osztályra, hogy:
```java
public class Person {
    [...]
    @ObservableProperty
    private String name;
}
```
Akkor a következőképpen iratkozhatunk fel az adott person objektum változásaira:
```java
    Person person = new Person();
    Person_._name.addChangeListener(person, new ValueChangeListener<String>() {
        @Override
        public void valueChanged(String newValue) {
            log.info("value changed to: " + newValue);
        }
    });
    person.setName("hello world");    // prints: "value changed to: hello world"
```
Hogy ez miért jó? Jelenleg elterjedten a dsweb-en és a synchronic-ban használjuk. Alapból önálló felhasználása valószínűleg nem nagyon lesz, hanem csak keretrendszerekben használjuk fel, de dsweb-ben írt webes alkalmazások esetén akár még az alkalmazásunk kódjában is előfordulhat, hogy valamilyen változásra így kívánunk figyelni.

A legfontosabb erre épülő tooling azonban az adatkötés.

# Adatkötések
Az adatkötéseket először egyébként nem is Observable esetekre dolgoztuk ki. Aki használt JSF-et és esetleg a [jsf-builder](https://github.com/Doctusoft/jsf-builder)-t, az egyébként is találkozhatott vele.

Az adatkötés fő motivációja például egy olyan Model-View-Presenter architektúrában készített oldal, ahol a presenteren levő Person entitást szerkesztjük. Ilyenkor, amikor betöltjük a Person példányt a presenterben, akkor a nézeten levő TextField-nek átadjuk, hogy mi épp a person neve. Aztán a mentés gombra kattintva a TextField értékét elkérjük, és beírjuk a Person.name property-be, majd ezt küldjük le a backendnek mentésre.

Az egészet azonban megközelíthetjük úgy is, hogy azt az adatot, hogy az adott beíró mezót a presenter-en levő person entitás name mezőjébe akarjuk írni, becsomagoljuk egy olyan egységbe, amelyen csak getValue és setValue metódusok vannak, és ezeket kezeli a TextField. Ez az egység lesz egy [ValueBinding](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean-binding/src/main/java/com/doctusoft/bean/binding/ValueBinding.java) (amit amúgy talán helyesebb lenne ValueExpression-nek hívni). Ezt pedig megépíthetjük az alábbi módon a view-ban:
```java
    textField.setBinding(Bindings.on(this)
        .get(PersonView_._presenter)
        .get(PersonPresenter_._person)
        .get(Person_._name));
```
Tehát megadjuk, hogy a nézet presenterén levő person entitás name propertyjét szerkeszti az adott textField.

Ez eddig szép és jó, de kérdés, hogy az adott getValue és setValue metódusokat mikor hívja meg a TextField komponens?

## Automatikus propagáció

És itt jön jól a fenti ```ObservableProperty```, mert ennek segítségével nem kell explicit megadnunk, hogy mikor kell adatot olvasni. A TextField az [ObservableValueBinding](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean-binding/src/main/java/com/doctusoft/bean/binding/observable/ObservableValueBinding.java) segítségével fel tud iratkozni a változásokra.

Bármikor, amikor a presenter új Person entitást olvas fel, a TextField frissíteni tudja az értékét. Amikor a felhasználó új éréket ír be, őneki csak a setValue-t kell meghívnia, és az értéke automatikusan a megfelelő helyre fog beíródni.

A GWT-s alkalmazások további sajátossága, hogy mindannyiszor, amikor a person szerkesztő képernyőre navigálunk, a presenterből új példány jön létre. A nézetből viszont csak legelőször jön létre példány és az a későbbi navigációkkor is megmarad (ez fontos, mert a nézetek a HTML DOM-ot is módosítják, így elég költséges a létrehozásuk). Ezért tehát elvileg kezelnünk kell a nézetben, hogy amikor új Presenter kerül alá, akkor onnan ismét felolvassuk az adatokat, nehogy az előzőleg szerkesztett Person adatai maradjanak ott. Az ObservableValueBinding megvalósítása azonban olyan, hogy ha a láncban bárhol változás van, akkor értesíti a TextField-et: tehát ha új presenter kerül beállításra a view-n, akkor felolvassa az új presenter-en levő új Person-t, és annak a nevét, és ez kerül majd kiírásra.

A View leírása ezért valamilyen szinten deklaratív marad: itt csak megadjuk, hogy mit akarunk az adott TextField-ben szerkeszteni, és a keretrendszer gondoskodik arról, hogy mindig a megfelelő adat legyen ott.

## Gyors példa
Magunk is kipróbálhatjuk, legyen például egy egyszerű [TestBean](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean-binding/src/test/java/com/doctusoft/common/core/bean/binding/observable/TestBean.java)-ünk:

```java
@AllArgsConstructor
public class TestBean {
	
	@ObservableProperty
	private String stringValue;

}
```

Majd az alábbi tesztet írhatjuk hozzá:

```java
@Test
	public void testTwoWayBindingSingleAttribute() {
		TestBean bean1 = new TestBean("abc");
		TestBean bean2 = new TestBean("123");
		// A bean2 (cél) stringValue-ját rákötjük a bean1 (forrás) stringValue-jára
		BindingRegistration binding =
                    Bindings.bind(
                         Bindings.obs(bean1).get(TestBean_._stringValue),          
                         Bindings.obs(bean2).get(TestBean_._stringValue));
		// A célként megadott helyre azonnal beíródik a forrás értéke, de ezután a két oldal egyenértékű
		assertEquals("abc", bean2.getStringValue());
		// Ha a bean1-et megváltoztatjuk
		bean1.setStringValue("changed");
		// akkor megváltozik a bean2
		assertEquals("changed", bean2.getStringValue());
		// és fordítva is, ha a bean2-t változtatjuk
		bean2.setStringValue("changed again");
		// akkor megváltozik a bean1 is.
		assertEquals("changed again", bean1.getStringValue());
		// És ha meggondoljuk magunkat, akkor feloldhatjuk a kötést (bár ilyet szinte sosem szoktunk)
		binding.unbind();
		// ezután pedig már ismét külön-külön állítgathatjuk az értékeket.
		bean1.setStringValue("bean1");
		bean2.setStringValue("bean2");
		assertEquals("bean1", bean1.getStringValue());
		assertEquals("bean2", bean2.getStringValue());
	}
```