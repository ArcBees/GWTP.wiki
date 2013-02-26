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

##Client Request
* Setting up the client request requires that the `DispatchAsync` be available which is injected in the constructor. [Source](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/client/application/home/HomePagePresenter.java#L47).
```java
//...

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
//...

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

//...
```

##Catching Global onSuccess or onFailure
Catching the onSuccess or onFailure for each request can be done by extending `AsyncCallback<T>`.

* `AsyncCallback<T>` class can be used and it looks like this:
```java
public interface AsyncCallback<T> {
  /**
   * Called when an asynchronous call fails to complete normally.
   * {@link IncompatibleRemoteServiceException}s, {@link InvocationException}s,
   * or checked exceptions thrown by the service method are examples of the type
   * of failures that can be passed to this method.
   * 
   * <p>
   * If <code>caught</code> is an instance of an
   * {@link IncompatibleRemoteServiceException} the application should try to
   * get into a state where a browser refresh can be safely done.
   * </p>
   * 
   * @param caught failure encountered while executing a remote procedure call
   */
  void onFailure(Throwable caught);

  /**
   * Called when an asynchronous call completes successfully.
   * 
   * @param result the return value of the remote produced call
   */
  void onSuccess(T result);
}
```

* A Extending it will allow you to catch the onFailure or onSuccess. In this example the onFailure is caught so it could be used to notify the user of the failure. [Source](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/client/dispatch/AsyncCallbackImpl.java).
```java
public abstract class AsyncCallbackImpl<T> implements AsyncCallback<T> {
    @Override
    public void onFailure(Throwable caught) {
        Window.alert("Communication to the server has failed.");
    }
}
``` 