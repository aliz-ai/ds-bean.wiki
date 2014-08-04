To properly use our magic beans, you have to configure both lombok-ds and ds-bean-apt on the project.

* To use lombok-ds, add the com.doctusoft:lombok-ds:0.2.8 (or later) dependency from repo.doctusoft.com to your project. You also have to add it to your eclispe installation, see http://projectlombok.org/ for further details. Lombok-ds can rewrite classes for you, so it can generate specific listeners and setters for ObservableProperty. For simple Properties and MethodRefs, you don't need lombok-ds.
* To use generated property and method literals, add com.doctusoft:ds-bean-apt:0.3.2 (or later) to your project dependencies.
* To use it from eclipse, you best add the m2e-apt plugin from the marketplace. Then go to Preferences, Maven, Annotation Processing and select "Automatically configure JDT APT ...". Then import or update your maven projects. You can check if the configuration is right in Project Properties, Java Compiler, Annotation Processing and the Factory Path.
* If you are developing a GWT and/or GAE application, see the [gwt-light project setup page](https://github.com/Doctusoft/gwt-light/wiki/Project-Setup-In-Eclipse) for further configuration tweaks.

If you are using the generated classes in GWT, add this snippet to your pom to make the generated sources available in GWT compilation.

```xml
<!-- make APT generated sources available in GWT compilation -->
			<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>build-helper-maven-plugin</artifactId>
				<version>1.7</version>
				<executions>
					<execution>
						<id>add-source</id>
						<phase>generate-sources</phase>
						<goals>
							<goal>add-source</goal>
						</goals>
						<configuration>
							<sources>
								<source>${project.build.directory}/generated-sources/annotations</source>
							</sources>
						</configuration>
					</execution>
				</executions>
			</plugin>
```

If your module will be used in another GWT project, you have to make sure that the APT generated sources are also packaged to the jar:
```xml
				<plugin>
					<artifactId>maven-resources-plugin</artifactId>
					<executions>
						<execution>
							<id>copy-resources</id>
							<phase>prepare-package</phase>
							<goals>
								<goal>copy-resources</goal>
							</goals>
							<configuration>
								<outputDirectory>${basedir}/target/classes</outputDirectory>
								<resources>
									<resource>
										<directory>${basedir}/target/generated-sources/annotations</directory>
									</resource>
								</resources>
							</configuration>
						</execution>
					</executions>
				</plugin>
```

## Some common problems
#### Duplicate Descriptor_ sources.
Yes, that's unfortunate, and we're working on that, but currently you have to always clean the project when building with maven, so instead of 'mvn install', use 'mvn clean install'.

#### Remaining Descriptor_ when deleting classes
When you delete a class in Eclipse, and that class had a generated descriptor class, the descriptor class won't get deleted automatically, and will raise compiler errors. Click Project -> Clean to resolve the issue.

#### M2e_apt won't update annotation processor configuration
Well, i'm not quite happy with m2e_apt. It adds all your dependencies to the annotation processor factory path, not just those that actually contain factories and their dependencies.
But the worse is that if you update the version of ds-bean-apt, it won't get automatically updated in the factory path (I've tried various buttons in various orders with no result). You have two options.
* Either manually edit the .factorypath file in the project root folder,
* or manually edit the factory path on the project properties page.
If you edit it from the properties page, you can use Insert Variable, select 'M2_REPO', then click extend, and search for the required dependency.

Ds-bean-apt actually needs only three jars in the factory path to work properly:
* ds-bean
* ds-bean-apt
* guava (16.0.1 is fine)

#### Objects with observable properties won't pass through GWT RPC
Yes, you need custom field serializes to prevent binding event listeners from being marshalled by GWT RPC. Of course they're provided with ds-bean. See [using with GWT RPC](https://github.com/Doctusoft/ds-bean/wiki/Bindings#using-with-gwt-rpc)