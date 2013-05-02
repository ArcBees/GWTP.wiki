#RPC Dispatch
Remote Procedure Call Dispatcher is a client server communication protocol. It serializes and deserializes the objects being sent over the wire. 

##Reference
* The example snippets are being taken from this Archetype [GWTP AppEngine Objectify](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes/gwtp-appengine-objectify).

##Overview
Setting up the dispatching requires a few parts:

* Client request. [Example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/client/application/admin/AdminPresenter.java#L68).
* Action class. [Example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/shared/dispatch/FetchAdminTaskCountAction.java).
* Result class. [Example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/shared/dispatch/FetchAdminTaskCountResult.java).
* Server dispatch handler. [Example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/server/dispatch/FetchAdminTaskCountHandler.java).
* Optional server dispatch server handler validator. [Example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/server/dispatch/validators/AdminActionValidator.java).

###More Action and Result Examples
* [Action & Result Examples](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/shared/dispatch)

##Client Request
* Setting up the client request requires that the `DispatchAsync` be available which is injected in the constructor. 
* In this example `AsyncCallbackImpl<T>` implements `AsyncCallback<T>`. Both can be used. The advantage of using `AsyncCallbackImpl<T>` allows the application to globally catch onFailures. See more below.
* [Source](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/client/application/home/HomePagePresenter.java#L47).
```java
private DispatchAsync dispatcher;

@Inject
public HomePagePresenter(final EventBus eventBus, final MyView view, final MyProxy proxy,
        final DispatchAsync dispatcher) {
    super(eventBus, view, proxy, ApplicationPresenter.TYPE_SetMainContent);

    this.dispatcher = dispatcher;
}
```

* Then a request can be setup like this. [Source](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/client/application/home/HomePagePresenter.java#L61).
```java
private void fetchTask() {
    FetchTaskAction action = new FetchTaskAction();
    action.setTaskId(1l);

    dispatcher.execute(action, new AsyncCallbackImpl<FetchTaskResult>() {
        @Override
        public void onSuccess(FetchTaskResult result) {
            displayTask(result.getTask());
        }
    });
}
```

##Shared Action
Action designates the call taken place and carries the object(s) to the server. The action is shared with both the client and server and the encapsulated objects must be serializable. The contained objects must implement `IsSerializable` or `Serializable`.

* Example Action. [Source](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/shared/dispatch/FetchAdminTaskCountAction.java).
```java
public class FetchAdminTaskCountAction extends UnsecuredActionImpl<FetchAdminTaskCountResult> {
    public FetchAdminTaskCountAction() {
    }
}
```

##Shared Result
Result designates the response to the call and carries the objects(s) back to the client. The result is shared with both client and server and the encapsulated objects must be serializable. The contained objects must implement `IsSerializable` or `Serializable`.

* Example Result. [Source](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/shared/dispatch/FetchAdminTaskCountResult.java).
```java
public class FetchAdminTaskCountResult implements Result {
    private Integer totalTasks;

    public FetchAdminTaskCountResult() {
    }

    public FetchAdminTaskCountResult(Integer totalTasks) {
        this.totalTasks = totalTasks;
    }
    
    public Integer getTotalTasksCount() {
        return totalTasks;
    }
}
```

##Catching onSuccess or onFailure Globally
Catching the onSuccess or onFailure for each request can be done by extending `AsyncCallback<T>`.

* `AsyncCallback<T>` class can be used and it looks like this:
```java
public interface AsyncCallback<T> {
  void onFailure(Throwable caught);

  void onSuccess(T result);
}
```

* Implementing `AsyncCallback<T>` will allow you to catch the onFailure and/or the onSuccess. In this example the onFailure is caught so it could be used to notify the user of the failure. [Source](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/client/dispatch/AsyncCallbackImpl.java).
```java
public abstract class AsyncCallbackImpl<T> implements AsyncCallback<T> {
    @Override
    public void onFailure(Throwable caught) {
        Window.alert("Communication to the server has failed.");
    }
}
```