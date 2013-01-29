##Latest Version
[Find the lastest version listed here](https://github.com/ArcBees/GWTP) 

##GWTP Dependencies
To enable GWTP in your pom.xml add the dependencies below. For more information on the available components see [library overview](https://github.com/ArcBees/GWTP/wiki/Overview-of-the-library). Define the `${gwtp.version}` property in your POM `<properties>`.

* Properties:
```xml
<properties>
    <gwtp.version>0.8-beta-1</gwtp.version>
</properties>
```

* Dependencies:
```xml
   <!-- MVP component -->
   <dependency>
     <groupId>com.gwtplatform</groupId>
     <artifactId>gwtp-mvp-client</artifactId>
     <version>${gwtp.version}</version>
     <scope>provided</scope>
   </dependency>

   <!-- Dispatch component -->
   <dependency>
     <groupId>com.gwtplatform</groupId>
     <artifactId>gwtp-dispatch-client</artifactId>
     <version>${gwtp.version}</version>
     <scope>provided</scope> <!-- Remove for GWTP 0.5.1 and earlier -->
   </dependency>

   <dependency>
     <groupId>com.gwtplatform</groupId>
     <artifactId>gwtp-dispatch-server-guice</artifactId>
     <!-- Or, if you use spring:
     <artifactId>gwtp-dispatch-server-spring</artifactId> -->
     <!-- For GWTP 0.5.1 and earlier:
     <artifactId>gwtp-dispatch-server</artifactId> -->
     <version>${gwtp.version}</version>
   </dependency>

   <!-- Crawler component -->
   <dependency>
     <groupId>com.gwtplatform</groupId>
     <artifactId>gwtp-crawler</artifactId>
     <version>${gwtp.version}</version>
   </dependency>

   <!-- Annotation component -->
   <dependency>
     <groupId>com.gwtplatform</groupId>
     <artifactId>gwtp-processors</artifactId>
     <version>${gwtp.version}</version>
     <scope>provided</scope>
   </dependency>

   <!-- Tester component -->
   <dependency>
     <groupId>com.gwtplatform</groupId>
     <artifactId>gwtp-tester</artifactId>
     <version>${gwtp.version}</version>
     <scope>test</scope>
   </dependency>
```

## Snapshots
Snapshots of the current version are regularly deployed. If you want to try the bleeding edge changes use the snapshot dependencies. 

* Using snapshot dependencies looks like this. Get the lastest snapshot version from [here](https://github.com/ArcBees/GWTP).
```xml
<properties>
    <gwtp.version>0.8-beta-1-SNAPSHOT</gwtp.version>
</properties>

<repositories>
    <repository>
        <id>sonatype.snapshots</id>
        <name>Sonatype snapshot repository</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
        <layout>default</layout>
    </repository>
</repositories>
```

##Manual Dependency Download
For those who want to download the dependencies manually in a easy fashion this is what is suggested. 

* Create a java project
* Install maven into IDE if needed.
* Download this [pom.xml](https://gist.github.com/4666272)
* run 'mvn package' in the pom.xml directory.
* copy the jars wanted from the target/project/WEB-INF/lib directory to the desired location.

#Custom Pom Configuration Options

##Resources
When putting files into the resources directory the resources will need to be defined in the pom.xml.

* Describe the resource directories something like this:
```
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
        </resource>
    </resources>

    <testResources>
        <testResource>
            <directory>src/test/resources</directory>
            <includes>
                <include>**/*.properties</include>
                <include>**/*.feature</include>
            </includes>
        </testResource>
    </testResources>
</build>
```

##Annotation Processor
Configuring maven to generate the @annotated classes for the boilerplate generation. [[Boilerplate-Generation]] goes over this features uses.

* Configure the resources:
```
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
        </resource>
        <resource>
            <directory>${project.build.directory}/generated-sources/apt</directory>
        </resource>
        <resource>
            <directory>${project.build.directory}/generated-sources/gwt</directory>
        </resource>
    </resources>
</build>
```

* Add the processor dependency:
```
<dependency>
    <groupId>com.gwtplatform</groupId>
    <artifactId>gwtp-processors</artifactId>
    <version>${gwtp.version}</version>
    <scope>provided</scope>
</dependency>
```

* Wire up the annotation processor plugin to run when `mvn clean generate-sources` is ran. Or use `mvn clean package`.
```
<plugins>
     <!-- Run annotation processors on src/home/java sources -->
    <plugin>
        <groupId>org.bsc.maven</groupId>
        <artifactId>maven-processor-plugin</artifactId>
        <version>2.1.0</version>
        <executions>
            <execution>
                <id>process</id>
                <goals>
                    <goal>process</goal>
                </goals>
                <phase>generate-sources</phase>
            </execution>
        </executions>
        <dependencies>
            <dependency>
                <groupId>com.gwtplatform</groupId>
                <artifactId>gwtp-processors</artifactId>
                <version>${gwtp.version}</version>
            </dependency>
        </dependencies>
    </plugin>
    
    <!-- Copy the generated classses -->
    <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>build-helper-maven-plugin</artifactId>
        <version>1.5</version>
        <executions>
            <execution>
                <id>add-source</id>
                <phase>generate-sources</phase>
                <goals>
                    <goal>add-source</goal>
                </goals>
                <configuration>
                    <sources>
                        <source>${project.build.directory}/generated-sources/apt</source>
                        <source>${project.build.directory}/generated-sources/gwt</source>
                    </sources>
                </configuration>
            </execution>
        </executions>
    </plugin>
</plugins>
```

###Generate Resources
To generate the resources simply run `mvn clean generate-resources` or `mvn clean package`.

###Eclipse Automated Resource Building
For the Eclipse users the lifecycle mapping plugin has to be added to the pom.xml. This will allow the Eclipse builder to automatically build the annotated resources when the project builds. Although the project may need to be refreshed so the class shows up. If this plugin is used selecting Project > Clean will update the resources directory. During the first project setup, Maven Update may need to be applied twice so the generated sources directories link up automatically. 

* Include this in the pom for Eclipse workspace building to update resources. *Refresh* by right clicking on project. 
```xml
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.eclipse.m2e</groupId>
                <artifactId>lifecycle-mapping</artifactId>
                <version>1.0.0</version>
                <configuration>
                    <lifecycleMappingMetadata>
                        <pluginExecutions>
                            
                            <pluginExecution>
                                <pluginExecutionFilter>
                                    <groupId>org.bsc.maven</groupId>
                                    <artifactId>maven-processor-plugin</artifactId>
                                    <versionRange>[2.0.5,)</versionRange>
                                    <goals>
                                        <goal>generate-sources</goal>
                                    </goals>
                                </pluginExecutionFilter>
                                <action>
                                    <execute />
                                </action>
                            </pluginExecution>

                        </pluginExecutions>
                    </lifecycleMappingMetadata>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```