Moving from .7 to 1.0 and the changes that have occurred. 

## Changes
There are a few breaking changes and some changes that are built by the generator to make life easier. Listed are a the changes that will affect migration to 1.0. 

1. Bootstrapping
 - added auto Ginjector interfacing
 - application ginjector 
 - entrypoint
2. Widget to IsWidget Slots

##Removed Ginjector Interface
This application ginjector interface no longer has to be built. Its now built by the generator. And in special cases can be overridden. 

```java
@GinModules({DispatchAsyncModule.class, MyModule.class})
public interface MyGinjector extends Ginjector {
  EventBus getEventBus();
  Provider<MainPagePresenter> getMainPagePresenter();
  PlaceManager getPlaceManager();
  AsyncProvider<ResponsePresenter> getResponsePresenter();
}
```

##Bootstraping

##Slots

From: `addToSlot(Widget widget) {}`
To:   `addToSlot(IsWidget widget) {}`
