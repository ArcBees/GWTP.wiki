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