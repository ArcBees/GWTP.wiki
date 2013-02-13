This explains bootstrapping and using resources.

##Reference
* TODO - link to tabs sample

##CSS Injection
Loading resources is as simple as binding a eager singleton in the ClientModule.

* Example of binding resource loader in the client module.
```java
public class ClientModule extends AbstractPresenterModule {
    @Override
    protected void configure() {
        install(new DefaultModule(DefaultPlaceManager.class));
        install(new ApplicationModule());
        //...
        
        // Load and inject CSS resources
        bind(ResourceLoader.class).asEagerSingleton();
    }
}
```

* Example of the ResourceLoader class using `ensureInjected()`:
```java
public class ResourceLoader {
    @Inject
    public ResourceLoader(AppResources resources) {
        resources.styles().ensureInjected();
        resources.sprites().ensureInjected();
        
        //... Inject more css into the document here on boot
    }
}
```

## Bootstrapping Resources
Instantiating the Messages and Constant resource types for use with dependency injection can be done by extending the ginjector.

* Add this to the GWT project module.
```xml
<set-configuration-property name="gin.ginjector.extensions"
     value="com.gwtplatform.samples.tab.client.gin.GinjectorExtension"/>
``` 

* Setup the GinjectorExtension class:
```java
public interface GinjectorExtension {
    AppConstants getAppConstants();
    AppMessages getAppMessages();
}
```

* AppMessages might be setup like this:
```java
@LocalizableResource.DefaultLocale("en")
public interface AppMessages extends Messages {
     String iWillOrderNumberOf(Integer number);
}
```
* And AppMessages might be used like this:
```java
//...
    private final AppConstants appConstants;
    private final AppMessages appMessages;

    @Inject
    public HomeNewsView(Binder uiBinder, final AppResources resources, 
            final AppConstants appConstants, final AppMessages appMessages) {
        this.resources = resources;
        this.appConstants = appConstants;
        this.appMessages = appMessages;

        initWidget(uiBinder.createAndBindUi(this));
    }
//...
```
