Method Literals cover the most basic use-cases where otherwise Java 8 lambdas would be useful. This however works well with Java 7 and thus current versions of GWT. The basic difference though is that while lambdas hide the actual implementation behind an interface, Method Literals provide static type-safe information about the underlying method (these kinds of literals are only present for Classes in Java).

##Method Literals

If a method 'example' is annotated with the @MethodRef annotation, a static field '__example' will be generated on the class, of type [ClassMethodReference](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean/src/main/java/com/doctusoft/common/core/bean/ClassMethodReference.java). There's a public apply method on this class that invokes the method given the target object and parameters. It does not rely on reflection, so it's fast and works with GWT.

Another, non-static field '_example' will be generated of type [ObjectMethodReference](https://github.com/Doctusoft/ds-bean/blob/master/ds-bean/src/main/java/com/doctusoft/common/core/bean/ObjectMethodReference.java) that already holds the target object, so it's apply method only takes the invoke parameters.

To provide type-safety over the arguments as well, classes like ClassMethodRefernce0<Cls, ReturnType> for zero-argument methods, ClassMethodReference1<Cls, ReturnType, Param0> and so on are there, and similarly ObjectMethodReference0, ObjectMethodReference1.

The code below for example
```java
public class SomeClass {
    @MethodRef
    public String someMethod(int argument);
}
```

Will generate:
```java
    public static final ClassMethodReference1<SomeClass, String, Integer> __someMethod = ...;
    public final ObjectMethodReference1<SomeClass, String, Integer> _someMethod = __someMethod.on(this);
```

##Event binding
As neither lambdas, neither delegates or events were present prior to Java 8, UI development had a lot of inconveniences as compared to C# or even Javascript in some aspects.

When using AWT/Swing or GWT, you can simplify using listeners, for example:
```java
    button.addClickHandler(click(this._save));
    // or better
    button.addClickHandler(click(presenter._save));
```
All you have to implement is a click method (that can be statically imported) that wraps the method reference to the event listener interface you use (this case is automatically coverred in Java 8, but we can't achieve this ease with code generation).

```java
	public static ClickHandler click(final ObjectMethodReference0<?, ?> methodRef) {
		return new ClickHandler() {
			@Override
			public void onClick(ClickEvent event) {
				methodRef.invoke();
			}
		};
	}
```
You can also wrap GWT AsyncCallbacks to implement a kind of Future or Promise pattern.

This way your UI code can be much easier to read.

As these event wrappers are easy to implement, they are not included in the ds-bean package so that it doesn't have references on specific UI frameworks. On popular need, we of course can however create ds-bean-swing, ds-bean-gwt packages for example, if you're willing to contribute ;)