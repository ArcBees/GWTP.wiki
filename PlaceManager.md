About the PlaceManager...

#Setup

##Initializing PlaceManager
Bind the PlaceManager

#Annotations

##@DefaultPlace

##@ErrorPlace

##@UnauthorizedPlace

##DefaultPlaceManager
Binding the `DefaultModule()` will initialize the `DefaultPlaceManager`. But its important to note that the default places have to be bound for `@DefaultPlace`, `@ErrorPlace` and `@UnauthorizedPlace`. 

* Example of setting up the `DefaultPlaceManger` through the `DefaultModule`
```java
public class ClientModule extends AbstractPresenterModule {
  @Override
  protected void configure() {
    // DefaultModule initializes the DefaultPlaceManger
    install(new DefaultModule());
    install(new ApplicationModule());

    bindConstant().annotatedWith(DefaultPlace.class).to(NameTokens.home);
    bindConstant().annotatedWith(ErrorPlace.class).to(NameTokens.home);
    bindConstant().annotatedWith(UnauthorizedPlace.class).to(NameTokens.home);
  }
}
```

#Presenter Calls
