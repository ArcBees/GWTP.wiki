Using events in GWTP.

##UiHandlers
See more on [[UiHandlers]]

##Event Generation
See more on event [[Boilerplate Generation]].

##Events
Creating events fired on the `EventBus` and this decouples widgets and presenters in the application. 

###Global event without a data member.

* Example of a `GlobalEvent` without a data member:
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
* Fire the `GlobalEvent` from any presenter like this:
```java
GlobalEvent.fire(this);
```

###Global event with a data member

* Example of a `GlobalEvent` with a data member:
```java
import com.google.gwt.event.shared.EventHandler;
import com.google.gwt.event.shared.GwtEvent;
import com.google.gwt.event.shared.HasHandlers;
import com.google.web.bindery.event.shared.HandlerRegistration;

public class GlobalDataEvent extends GwtEvent<GlobalDataEvent.GlobalDataHandler> {
    private String data;
    
    protected GlobalDataEvent() {
        // Possibly for serialization.
    }
    
    public GlobalDataEvent(String data) {
        this.data = data;
    }

    public static void fire(HasHandlers source, String data) {
        GlobalDataEvent eventInstance = new GlobalDataEvent(data);
        source.fireEvent(eventInstance);
    }

    public static void fire(HasHandlers source, GlobalDataEvent eventInstance) {
        source.fireEvent(eventInstance);
    }

    public interface HasGlobalDataHandlers extends HasHandlers {
        HandlerRegistration addGlobalHandler(GlobalDataHandler handler);
    }

    public interface GlobalDataHandler extends EventHandler {
        public void onGlobalEvent(GlobalDataEvent event);
    }

    private static final Type<GlobalDataHandler> TYPE = new Type<GlobalDataHandler>();

    public static Type<GlobalDataHandler> getType() {
        return TYPE;
    }

    @Override
    public Type<GlobalDataHandler> getAssociatedType() {
        return TYPE;
    }

    @Override
    protected void dispatch(GlobalDataHandler handler) {
        handler.onGlobalEvent(this);
    }
    
    public String getData() {
        return this.data;
    }
}
```
* Fire the `GlobalDataEvent` from any presenter like this:
```java
String data = "Sending some data with the event";
GlobalDataEvent.fire(this, data);
```

### Event Source
Setting the source on fireEvent with your own objects.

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

##Register Handlers in Presenters

* Example of registering a click Handler in the presenter
```java
@Override
protected void onBind() {
  super.onBind();

  registerHandler(getView().getSendButton().addClickHandler(
      new ClickHandler() {
        @Override
        public void onClick(ClickEvent event) {
          // do something
        }
      }));
}
```