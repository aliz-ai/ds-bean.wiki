Along with type-safe queries (our framework for that is not yet to be released) the second most common motivation for Property Literals are type-safe Bindings. You can use these bindings when [creating JSF views from Java code](http://java.dzone.com/articles/creating-jsf-pages-pure-java), or when implementing a Model-View-Presenter pattern in GWT for example. The JSF tooling is now made public as [jsf-builder](https://github.com/Doctusoft/jsf-builder)

##Bindings

The basis of all this functionality is the [ValueBinding](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean-binding/src/main/java/com/doctusoft/common/core/bean/binding/ValueBinding.java) interface and special builders to create instances of this.
```java
public interface ValueBinding<T>  {
	T getValue();
	void setValue(T value);
}
```

If you're a bit familiar with EL expressions most commonly known from JSF, you remember that you usually bind an input field to #{personBacking.personDto.firstName} for example. When using MVP you'd write #{personPresenter.personDto.firstName}. To create a binding like that, you write:
```java
    Bindings.on(this)
        .get(PersonViewImpl_._presenter)
        .get(PersonPresenter_._personDto)
        .get(PersonDto_._firstName);
```
This will create a ValueBinding<String> instance. This can be wrapped to be an EL ValueBinding and passed to any JSF UIData component, or bound to your GWT Label or Textbox component for example. The chained expression uses a [ValueBindingBuilder](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean-binding/src/main/java/com/doctusoft/common/core/bean/binding/ValueBindingBuilder.java) in the background. Currently it only supports simple property access and conversions (see below), but it can be easily extended to provide list index or map key access for example, or anything you need in your project.

##Observable
Observable value bindings are extensions over the simple bindings above. When used with JSF, the simple value bindings are enough, but when using Swing or GWT, where there are no explicit render and update cycles, you might need instant and automatic propagation of value changes. The [ObservableValueBinding](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean-binding/src/main/java/com/doctusoft/common/core/bean/binding/observable/ObservableValueBinding.java) interface extends value binding with listener registration:

```java
public interface ObservableValueBinding<T> extends ValueBinding<T> {
	ListenerRegistration addValueChangeListener(ValueChangeListener<T> listener);
}
```
To create an observable binding, you have to start with Bindings.obs instead of Bindings.on:

```java
    Bindings.obs(this)
        .get(PersonViewImpl_._presenter)
        .get(PersonPresenter_._personDto)
        .get(PersonDto_._firstName);
```
This uses a special [ObservableChainedValueBindingBuilder](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean-binding/src/main/java/com/doctusoft/common/core/bean/binding/observable/ObservableChainedValueBindingBuilder.java) in the background.

##Data Structures
When implementing various UI tooling, [dsweb](https://github.com/Doctusoft/dsweb) for example, reacting to simple attribute changes is not sufficient to cover all our binding needs. A simple example is a table or list on the UI. Thus, three most commonly used utility classes are introduced: `ObservableList`, `ObservableSet` and `ObservableMap`. You can attach _insert_ and _remove_ listeners to these objects, so you can react to more fine grained data change events.

When you bind a list widget to an ObservableList on your presenter for example, you have to listen to two kinds of events: either elements are added to or removed from the list, or the entire list instance changes. If the entire list instance changes, you have to unregister previous listeners and attach listeners to the new one. To faciliate this task, you can you the `ListBindingListener` class:

```java
new ListBindingListener(observableListBinding) {
    public void inserted(ObservableList<T> list, int index, T element) {
        // TODO handle item insertion
    }    
    public void removed(ObservableList<T> list, int index, T element) {
        // TODO handle item deletion
    }
}
```
If the entire list changes, it will be translated to single remove and insert events. This is of course not the most efficient in some cases.

##Using with GWT RPC
Automatic change propagation uses lombok generated fields of type PropertyListeners. It is not transient by default, but they are not GWT serializable. If you pass a DTO (a.k.a Value Object) that has observable properties through a GWT interface, you basically don't want the binding event listeners to be marshalled too. To prevent GWT from trying to serialize event listeners, include

```xml
		<dependency>
			<groupId>com.doctusoft</groupId>
			<artifactId>ds-bean-gwt</artifactId>
		</dependency>
```
this dependency to your project. This has custom field serializers that will not transfer any data for PropertyListeners and will transfer ObservableList-s as simple ArrayLists.

##Using with Objectify or other frameworks
When creating an appengine application you will probably also want to create @ObservableProperty-s on objectify entities. The problem with this is that objectify will try to persist the automatically generated PropertyListener fields also. To prevent objectify doing this, we have to put an @Ignore annotation on these fields.
To provide a solution that will probably suit all later possible needs, lombok-ds will not generate these listener fields if they already exist. So in these special cases, you can manually declare the listener fields, and modify them as you need: you can put annotations on them or declare them transient. For example:

```java
public class MyEntity {
    @ObservableProperty
    private String name;

    @Ignore
    PropertyListeners<String> $$name$listeners;
}
```

The listener type is PropertyListeners, the name is "$$" + fieldName + "$listeners" and the field is advised to be unitialized. It should have package or public visibility.