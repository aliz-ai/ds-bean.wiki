To properly use our magic beans, you have to configure both lombok-ds and ds-bean-apt on the project.

* To use lombok-ds, add the com.doctusoft:lombok-ds:0.2.4 (or later) dependency from repo.doctusoft.com to your project. You also have to add it to your eclispe installation, see http://projectlombok.org/ for further details. Lombok-ds can rewrite classes for you, so it can generate specific listeners and setters for ObservableProperty. For simple Properties and MethodRefs, you don't need lombok-ds.
* To use generated property and method literals, add com.doctusoft:ds-bean-apt:0.2.4 (or later) to your project dependencies.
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