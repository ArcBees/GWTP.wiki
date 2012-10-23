##Introduction
Since version 0.5 GWTP is published to Maven Central. Simply add one or more of the following sections to your POM dependencies:

```java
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