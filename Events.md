Using events in GWTP.

##UiHandlers
See more on [[UiHandlers]]

##Event Generation
See more on event [[Boilerplate Generation]].

##Build Event
Creating global events that can be sent across the event bus decouples widgets and presenters in the application. 

* Example of a `GlobalEvent` with out sending any data in the event.
```java
import com.google.gwt.event.shared.EventHandler;
import com.google.gwt.event.shared.GwtEvent;
import com.google.gwt.event.shared.HasHandlers;
import com.google.web.bindery.event.shared.HandlerRegistration;

public class GlobalEvent extends GwtEvent<GlobalEvent.GlobalHandler> {
    protected GlobalEvent() {
        // Possibly for serialization.
    }

    public static void fire(HasHandlers source) {
        GlobalEvent eventInstance = new GlobalEvent();
        source.fireEvent(eventInstance);
    }

    public static void fire(HasHandlers source, GlobalEvent eventInstance) {
        source.fireEvent(eventInstance);
    }

    public interface HasGlobalHandlers extends HasHandlers {
        HandlerRegistration addGlobalHandler(GlobalHandler handler);
    }

    public interface GlobalHandler extends EventHandler {
        public void onGlobalEvent(GlobalEvent event);
    }

    private static final Type<GlobalHandler> TYPE = new Type<GlobalHandler>();

    public static Type<GlobalHandler> getType() {
        return TYPE;
    }

    @Override
    public Type<GlobalHandler> getAssociatedType() {
        return TYPE;
    }

    @Override
    protected void dispatch(GlobalHandler handler) {
        handler.onGlobalEvent(this);
    }
}
```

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