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
4. PlaceRequest uses upgraded to use builder

##Migration Changes
When using the GWTP defaults many changes have occurred to eliminate boiler plate.  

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

###Application Module Configuration
The main application module configuration has slightly changed. GWTP has added a default place manager. Below displays how to setup the basic defaults for GWTP and it can all be overridden as well. Also note the RPC dispatch module configuration has changed. 

```java
public class ClientModule extends AbstractPresenterModule {
    @Override
    protected void configure() {
        // DefaultModule instantiates a Place Manager
        install(new DefaultModule());
        install(new DispatchAsyncModule.Builder().build());
        install(new ApplicationModule());

        // DefaultPlaceManager Places
        bindConstant().annotatedWith(DefaultPlace.class).to(NameTokens.home);
        bindConstant().annotatedWith(ErrorPlace.class).to(NameTokens.error);
        bindConstant().annotatedWith(UnauthorizedPlace.class).to(NameTokens.unauthorized);
    }
}
```
