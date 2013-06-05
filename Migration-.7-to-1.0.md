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
Switching straight over from 0.7 doesn't need any special modifications other than incrementing the dependency. But to take advantage of the new default features, to the [[Bootstrapping]] and we will over the basics here. 

1. Remove inherits MVP (TODO)
2. Add:(TODO)

```xml
    <inherits name='com.gwtplatform.mvp.MvpWithEntryPoint'/>
    <!-- Replace com.arcbees.project... to project package path -->
    <extends-configuration-property name="gin.ginjector.modules"
                                    value="com.arcbees.project.client.gin.ClientModule"/>
```

```java
private static final ApplicationController controller = GWT.create(ApplicationController.class);
public void onModuleLoad() {
  controller.init();
}
```
3. DefaultPlace...