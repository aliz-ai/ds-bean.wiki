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