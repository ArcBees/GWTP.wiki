#Getting Started

##Project Creation

* Select a Archetype to start your project from [here](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes).
* Run the maven command in the code below this in the terminal or console on your operating system.

```
mvn archetype:generate -DarchetypeGroupId=com.arcbees.archetypes \
-DarchetypeArtifactId=gwtp-appengine-basic-archetype \
-DarchetypeVersion=1.0-SNAPSHOT \
-DgroupId=com.projectname \
-DartifactId=new-project-name \
-DarchetypeRepository=https://oss.sonatype.org/content/repositories/snapshots/
```

##IDE Project Import

* Import the created project into an IDE.
  * [IntelliJ IDEA Import Instructions](http://c.gwt-examples.com/home/maven/ide-import/intellij-idea)
  * [Eclipse Import Instructions](http://c.gwt-examples.com/home/maven/ide-import/eclipse)


