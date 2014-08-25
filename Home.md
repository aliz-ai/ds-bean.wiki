The ds-bean project, along with lombok-ds extensions, provides specific tooling around POJO data beans and more.

* [Properties](https://github.com/Doctusoft/ds-bean/wiki/Properties) provide static type-safe property literals that can be the basis of various frameworks
* [MethodRef](https://github.com/Doctusoft/ds-bean/wiki/MethodRef) method literals provide static type-safe method literals. Most of its use cases are better covered with Java 8 lambdas, this however is a good fallback for Java 7 and GWT (until Java 8 support comes to GWT).
* [Bindings](https://github.com/Doctusoft/ds-bean/wiki/Bindings) are based on the Properties tooling. They can be used in GWT for example to better implement an MVP architecture, or to create type-safe value binding for JSF views created from Java code. Bindings also provide the basis of a model synchronization framework that is going to be released publicly later.
* [ModelObjects](https://github.com/Doctusoft/ds-bean/wiki/ModelObjects) provide some more functionality to framewokrs.
* [Other goodies](https://github.com/Doctusoft/ds-bean/wiki/OtherGoodies) provide some more functionality to framewokrs.


Here's [how to set it up in Eclipse](https://github.com/Doctusoft/ds-bean/wiki/Using-APT-on-your-project)

A good example of using this tooling a cleaner MVP implementation introduced here: [http://java.dzone.com/articles/ease-angular-gwt](http://java.dzone.com/articles/ease-angular-gwt)

Building with this kind of code generation can make your code a lot easier to read and maintain, there are some slight [Drawbacks](https://github.com/Doctusoft/ds-bean/wiki/Drawbacks) though.

[Release Notes](https://github.com/Doctusoft/ds-bean/wiki/ReleaseNotes)