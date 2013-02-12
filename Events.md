Using events in GWTP.

##UiHandlers
See more on [[UiHandlers]]

##Event Generation
See more on event [[Boilerplate Generation]].

## Setting the source on fireEvent with your own objects
Since we already implemented that way of working with our presenter, place manger and proxy, here's how to implement this feature on any other objects.

```java
public abstract class MyCustomCallback<T> implements AsyncCallback<T>, HasEventBus {
  @Inject
  private static EventBus eventBus;

  @Override
  public void onFailure(Throwable caught) {
    ShowMessageEvent.fire(this, "Oops! Something went wrong!");
  }

  @Override
  public void fireEvent(GwtEvent<?> event) {
      eventBus.fireEvent(this, event);
  }
}
```

`HasEventBus` here is important and also the static injection of the eventBus on your custom object.