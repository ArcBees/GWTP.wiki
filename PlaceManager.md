About the PlaceManager... More notes coming soon. (Builtin full feature coming in rc-2)

##Builtin DefaultPlaceManager
Binding the `DefaultModule()` will initialize the `DefaultPlaceManager`. But it's important to note that the default places have to be bound for `@DefaultPlace`, `@ErrorPlace` and `@UnauthorizedPlace` depending on use of them.

* Example of setting up the `DefaultPlaceManger` through the `DefaultModule`
```java
public class ClientModule extends AbstractPresenterModule {
  @Override
  protected void configure() {
    // DefaultModule initializes the DefaultPlaceManger
    install(new DefaultModule());
    install(new ApplicationModule());

    bindConstant().annotatedWith(DefaultPlace.class).to(NameTokens.home);
    bindConstant().annotatedWith(ErrorPlace.class).to(NameTokens.error);
    bindConstant().annotatedWith(UnauthorizedPlace.class).to(NameTokens.unauthorized);
  }
}
```

##Custom PlaceManager
Setting up a custom `PlaceManager` can be done by setting up the `DefaultModule` with the application's `PlaceManager.class`. 

* Example extending `PlaceManagerImpl` to build the application's `PlaceManager`
```java
package com.arcbees.project.client.place;

import com.google.inject.Inject;
import com.google.web.bindery.event.shared.EventBus;
import com.gwtplatform.mvp.client.annotations.DefaultPlace;
import com.gwtplatform.mvp.client.proxy.PlaceManagerImpl;
import com.gwtplatform.mvp.client.proxy.PlaceRequest;
import com.gwtplatform.mvp.client.proxy.TokenFormatter;

public class PlaceManager extends PlaceManagerImpl {
    private final PlaceRequest defaultPlaceRequest;

    @Inject
    public PlaceManager(final EventBus eventBus, final TokenFormatter tokenFormatter,
            @DefaultPlace final String defaultPlaceNameToken) {
        super(eventBus, tokenFormatter);
        this.defaultPlaceRequest = new PlaceRequest(defaultPlaceNameToken);
    }

    @Override
    public void revealDefaultPlace() {
        revealPlace(defaultPlaceRequest, false);
    }
}
```
* When using a custom `PlaceManager` instantiate the DefaultMoule with the `PlaceManager.class` like `DefaultModue(PlaceManager.class)`.
```java
public class ClientModule extends AbstractPresenterModule {
    @Override
    protected void configure() {
        // Use a custom PlaceManager class like this
        install(new DefaultModule(PlaceManager.class));
        install(new DispatchAsyncModule.Builder().build());
        install(new ApplicationModule());

        bindConstant().annotatedWith(DefaultPlace.class).to(NameTokens.home);
        bind(CurrentUserDto.class).asEagerSingleton();
    }
}
```

##Creating a PlaceManager Request
See [[URL Parameters]]