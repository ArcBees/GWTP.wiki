Moving from .7 to 1.0 and the changes that have occurred. 

## Changes
There are a few breaking changes and some changes that are built by the generator to make life easier. Listed are a the changes that will affect migration to 1.0. 

1. Default GWTP Bootstrapping
 - new project module inherits
 - removed project entrypoint
 - removed ginjector interface
 - added default placemanager
2. Changed Widget to IsWidget in Slots

## Migration Steps

##Bootstrapping
Bootstrapping can be done manually and following some of the steps may not be necessary. If you want to use the GWTP default configuration which sets up the most commonly used configuration, these steps may need to be done depending on the application configuration. 

###Project Module
* Change the GWTP inherits in the GWT project module. 1.0 [[Bootstrapping]] Configuration.
 - This adds the new MVP entrypoint and ginjector configuration. 

```xml
<?xml version='1.0' encoding='UTF-8'?>
<module rename-to='project'>
    <!-- Inherit the core Web Toolkit stuff. -->
    <inherits name='com.google.gwt.user.User' />
    <inherits name='com.google.gwt.inject.Inject' />

    <!-- Default css -->
    <inherits name='com.google.gwt.user.theme.standard.Standard' />
    <!-- <inherits name='com.google.gwt.user.theme.chrome.Chrome'/> -->
    <!-- <inherits name='com.google.gwt.user.theme.dark.Dark'/> -->

    <!-- Other module inherits -->
    <inherits name='com.gwtplatform.dispatch.Dispatch' />
    
    <inherits name='com.gwtplatform.mvp.MvpWithEntryPoint' />

    <source path='client' />
    <source path='shared' />

    <extends-configuration-property name="gin.ginjector.modules"  
         value="com.arcbees.project.client.gin.ClientModule"/>
</module>
```

###Entrypoint
* If the application uses the default GWTP configuration, remove the application entrypoint. If the application needs custom [[Bootstrapping]] see more with 1.0 [[Bootstrapping]].

* Remove this type entrypoint. An entrypoint can be used although it has been changed, see more on [[Bootstrapping]].
```java
public class Gwtpsample implements EntryPoint {
  public final MyGinjector ginjector = GWT.create(MyGinjector.class);
  public void onModuleLoad() {
    DelayedBindRegistry.bind(ginjector);
    ginjector.getPlaceManager().revealCurrentPlace();
  }
}
```

###Application Ginjector
The application default ginjector interface has been removed. It can be extended, see more on [[Bootstrapping]].

* This can be removed in replace GWTP will build it with a generator. 
```java
@GinModules({DispatchAsyncModule.class, MyModule.class})
public interface MyGinjector extends Ginjector {
  EventBus getEventBus();
  Provider<MainPagePresenter> getMainPagePresenter();
  PlaceManager getPlaceManager();
  AsyncProvider<ResponsePresenter> getResponsePresenter();
}
```
