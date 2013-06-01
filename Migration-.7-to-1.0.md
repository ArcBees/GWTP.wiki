Moving from .7 to 1.0 and the changes that have occurred. 

## Breaking Changes
1. Bootstrapping
 - added auto Ginjector interfacing
 - application ginjector 
 - entrypoint
2. Widget to IsWidget Slots

##Removed Ginjector 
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
