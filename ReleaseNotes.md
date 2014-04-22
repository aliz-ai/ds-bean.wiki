# Release notes

## 0.1.9
* ObservableList moved here.

## 0.1.8
* Two-way binding available through Bindings.bind
* A BindingRegistration is returned that can unbind
* < T, Key> Map< Key, T> Attributes.map(Iterable< T> elements, Attribute<? super T, Key> keyAttribute)

## 0.1.7
* generics fix
* Attributes.map(elements, keyAttribute, valueAttribute)

## 0.1.6
* Observable bindings

## 0.1.3
*  Projects restructured
* Value Binding added

## 0.1.2
* Added `ClassMethodLiteral` and `ObjectMethodLiteral` that will be generated with `@MethodRef` in lombok-ds-0.1.2.
* Deprecated `Attributes` and `AttributeImpl` classes that rely on reflection and apache common beanutils. Reflection based implementation runs slower and doesn't work with GWT. In the other hand, the new anonymous class based implementation generates lots of code, but that shouldn't be a problem.