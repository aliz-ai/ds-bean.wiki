Attributes (or better called Property Literals) are the most basic feature of ds-bean and lombok-ds.

## Property Literals
Property literals can help you create frameworks that can reflect bean properties in a type-safe way. The Hibernate Criteria API is a good example for that need, but our Value Binding support also relies on this feature.

### Usage
You can declare attribute literals with lombok-ds:
```java
public class SomeClass {
    @Attribute
    private String someProperty;
}
```
The code above will create an
```java
public static final Attribute<SomeClass, String> _someProperty;
```
on the class. Note that getters and setters will also be automatically generated, if not yet present.
The `Attribute` interface provides the following methods:
```java
public interface Attribute<Holder, Value> {
	Value getValue( Holder instance );
	void setValue( Holder instance, Value value );
	Class<Holder> getParent();
	Class<Value> getType();
	String getName();
}
```
Lombok-ds will implement this interface inline for each attribute. This works the fastest during runtime, and it also works with GWT.

If you can't use lombok-ds for some reason, you can manually create these literals using the `AttributeImpl` class in `ds-bean-reflected` - this relies on reflection, so it's a bit slower and works only in a JVM, not in GWT.

