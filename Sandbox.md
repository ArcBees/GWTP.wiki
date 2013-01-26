#Getting Started

##Project Creation
Project creation can be started by using a Maven Archetype to generate a project from a template. 

* Start by editing two of the Archetype creation attributes below. 
* Rename `com.projectname` to the domain of choice. 
* Rename `new-project-name` to the project name desired. (This has nothing to do with the GWT module name.)
* Run the maven command like the code below this in the terminal or console on your operating system.
* More Archetypes exist [here](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes) and have different configurations to start with. 
```
mvn archetype:generate -DarchetypeGroupId=com.arcbees.archetypes \
-DarchetypeRepository=https://oss.sonatype.org/content/repositories/snapshots/ \
-DarchetypeArtifactId=gwtp-appengine-basic-archetype \
-DarchetypeVersion=1.0-SNAPSHOT \
-DgroupId=com.projectname \
-DartifactId=new-project-name
```

##IDE Project Import
Choose an IDE to import the Maven project for easy modification and debugging.

* Import the created project into an IDE.
  * [IntelliJ IDEA Import Instructions](http://c.gwt-examples.com/home/maven/ide-import/intellij-idea)
  * [Eclipse Import Instructions](http://c.gwt-examples.com/home/maven/ide-import/eclipse)
* Once the project is imported, be sure to setup the Debugger and test it runs in hosted mode.

##Setup the Debugger