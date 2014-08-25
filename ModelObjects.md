#ModelObjects
ModelObjects provide some more fine-grained tooling. Java Reflection is really useful when creating meta-frameworks, but GWT doesn't support it, instead you can write code generators that can be later used with GWT.create. Ds-bean provides a 'cross-platform' solution: that works in the JVM and in GWT the same way.

When a class implements the [ModelObject](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean/src/main/java/com/doctusoft/bean/ModelObject.java) interface, your object will provide a ```getModelObjectDescriptor``` method. This method is not static, so frameworks can invoke it even if they don't know the type of the object. Note that currently due to technical difficulties with lombok, you have to explicitly declare ```implements ModelObject``` on every class, it's not enough to declare it on superclasses.

The obtained ModelObjectDescriptor the provides two methods (that are actually static):
```java
public interface ModelObjectDescriptor<Bean> {
	
	Iterable<ObservableProperty<?, ?>> getObservableProperties();
	
	ListenerRegistration addBeanChangeListener(Bean bean,
            BeanPropertyChangeListener<Bean> listener);
}
```

The list of ObservableProperties will contain all declared observable properties, including those from superclasses.

Adding a BeanPropertyChange listener can be used to listen to all property changes of the given bean with one single listener, not having to add listeners to each individual property. This will also save you listener object instances, when your frameworks wants to know about every change anyway.