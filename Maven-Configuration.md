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