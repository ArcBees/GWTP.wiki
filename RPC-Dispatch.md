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