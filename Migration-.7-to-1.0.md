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

###Entrypoint

```java
private static final ApplicationController controller = GWT.create(ApplicationController.class);
public void onModuleLoad() {
  controller.init();
}
```