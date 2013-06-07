Moving from .7 to 1.0 and the changes that have occurred. 

## Changes
There are a few breaking changes and some changes that are built by the generator to make life easier. Listed are a the changes that will affect migration to 1.0. 

1. Default GWTP Bootstrapping
 - new project module inherits
 - removed project entrypoint
 - removed ginjector interface
 - added default placemanager
 - dispatch module configuration change
2. Changed Widget to IsWidget in Slots
3. Removed uber-jar gwtp-all
4. PlaceRequest upgraded to use builder

##Migration Changes
When using the GWTP defaults many changes have occurred to eliminate boiler plate.  

###Dependencies
Update the project to the latest version. Find more on how to setup maven here [[Maven-Configuration]].

###Entrypoint
Switching straight over from 0.7 doesn't need any special modifications other than incrementing the dependency. But to take advantage of the new default features, to the [[Bootstrapping]] and we will over the basics here. GWTP is quite flexible, it provides defaults but each default is flexible and can be overridden. 

Upgrading the entry point to the default entry point. 

 1. Remove inherits MVP `com.gwtplatform.mvp.Mvp`
 2. Add default entrypoint: `<inherits name='com.gwtplatform.mvp.MvpWithEntryPoint'/>`

```xml
    <inherits name='com.gwtplatform.mvp.MvpWithEntryPoint'/>
    <!-- Replace com.arcbees.project... to project package path -->
    <extends-configuration-property name="gin.ginjector.modules"
             value="com.arcbees.project.client.gin.ClientModule"/>
```

3. Update the projects client module. Here is a good [example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-basic/src/main/java/com/arcbees/project/client/gin/ClientModule.java) to follow after. For more advanced configurations refer to [[Bootstrapping]] for loading and instantiating objects after application loads. 

##Hired Migration
Another option is hire a specialist from ArcBees to migrate your project with ease. Get a bid or costs from [ArcBees.com][http://arcbees.com].