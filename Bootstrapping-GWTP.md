#Bootrapping or Application Initialization
GWTP reduces the amount of code needed in order to get started with the MVP module.
The `Ginjector` and `ProviderBundle`'s are no longer required to be created and updated by hand, all you need to do is point GWTP to your [Gin](http://code.google.com/p/google-gin/) modules.

##Key Benefits
* No entry point has to be created which cuts down on the entry boilerplate code.
* Simply define the first gin module in `Project.gwt.xml` module.
* For custom application initialization logic can be described and initialized with annotating a class with @PreBootstrap and @Bootstrap. 
* Initialization standardization helps keep focus on business logic.  
* Code splitting optimizes large applications load time. 

##Feature Availability
The options available are to some extent available in previous versions of GWTP. The provided options have been available since `0.8-beta-1` release. 

### Application Examples
* [GWTP Basic Archetype](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes/gwtp-basic)
* [GWTP Basic Sample](https://github.com/ArcBees/GWTP-Samples/tree/master/gwtp-samples/gwtp-sample-basic)

### Source Example
GWTP allows for a simpler application entry point configuration. This cuts out more application initialization boilerplate. And it helps standardize the startup. Find this entry point use [here](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-basic/src/main/java/com/arcbees/project/Project.gwt.xml). 

```
<?xml version='1.0' encoding='UTF-8'?>
<module rename-to='project'>
    <!-- Inherit the core Web Toolkit stuff. -->
    <inherits name='com.google.gwt.user.User' />
    <inherits name='com.google.gwt.inject.Inject' />

    <!-- Default css -->
    <inherits name='com.google.gwt.user.theme.standard.Standard' />
    <!-- <inherits name='com.google.gwt.user.theme.chrome.Chrome'/> -->
    <!-- <inherits name='com.google.gwt.user.theme.dark.Dark'/> -->

    <!-- Other module inherits -->
    <inherits name='com.gwtplatform.dispatch.Dispatch' />
    
    <inherits name='com.gwtplatform.mvp.MvpWithEntryPoint' />

    <source path='client' />
    <source path='shared' />

    <set-configuration-property name="gin.ginjector.modules" value="com.arcbees.project.client.gin.ClientModule"/>
</module>
```

#Bootrapping Configuration Options

##Client Gin Modules
This will initialize the gin modules. Two methods exist for initializing the client gin modules.

* Defining one module add this to the `Project.gwt.xml` module.
```xml
<set-configuration-property name="gin.ginjector.modules"
     value="com.gwtplatform.samples.basic.client.gin.ClientModule"/>
```

* Defining more than one module add this the `Project.gwt.xml` module.
```xml
<set-configuration-property name="gin.ginjector.modules"
     value="com.gwtplatform.samples.basic.client.gin.ClientModule"/>
<extend-configuration-property name="gin.ginjector.modules" 
     value="com.gwtplatform.dispatch.client.gin.DispatchAsyncModule"/>
```

##EntryPoint
GWTP makes bootstrapping initialization even easier by taking care of the `EntryPoint`. This standardizes the application startup allowing the developer to concentrate more on the business logic.

* Adding GWTP's `EntryPoint` to the `Project.gwt.xml` to start the application.
```xml
<inherits name='com.gwtplatform.mvp.MvpWithEntryPoint'/>
```

* For `Project.gwt.xml` manual `EntryPoint` configuration inherit `com.gwtplatform.mvp.Mvp`, add an entry-point element and add the `EntryPoint` class. 
```xml
<inherits name='com.gwtplatform.mvp.Mvp'/>
<entry-point class='tld.domain.project.client.MyApplicationEntryPoint'/>
```
```java
public class MyApplicationEntryPoint implements EntryPoint {
    private static final ApplicationController controller = GWT.create(ApplicationController.class);
    public void onModuleLoad() {
        controller.init();
    }
}
```

###Previous EntryPoint Initialization
Previously the bootstrapped process was creating by the Ginjector with a call to `GWT.create()`. After that the `DelayedBindRegistry` is initialized and finally a call to `PlaceManager.revealCurrentPlace()` is made.

* Previously this is how the application was initialized. This is no longer needed if the above two formats are used.
```java
public void onModuleLoad() {
    ClientGinjector ginjector = GWT.create(ClientGinjector.class);
    DelayedBindRegistry.bind(ginjector);
    ginjector.getPlaceManager().revealCurrentPlace();
}
```

##@Bootstrap
`Bootstrapper`'s are really useful if you want to do anything before the `PlaceManager` calls revealCurrentPlace(). By default, when you don't have any custom `Bootstrapper` defined, GWTP will simply use it's `DefaultBootstrapper` which does exactly that. If you don't want this to happen, you can provide a custom `Bootstrapper` by creating a class that implements the `Bootstrapper` interface. By annotating it with `@Bootstrap`, GWTP will then substitute it's `DefaultBootstrapper` for your custom version. `Bootstrapper`'s can make use of [Gin's](http://code.google.com/p/google-gin/) dependency injection. Here's a simple example:

* Example use of the @Bootstrap annotation. This will override the `DefaultBootstrapper`.
```java
@Bootstrap
public class BootstrapperImpl implements Bootstrapper {
    private final PlaceManager placeManager;

    @Inject
    public BoostrapperImpl(PlaceManager placeManager) {
        this.placeManager = placeManager;
    }

    @Override
    public void onBootstrap() {
        doSomeCustomLogic();
        placeManager.revealCurrentPlace();
    }

    private void doSomeCustomLogic() {
       // ...
    }
}
```

##@PreBoostrap
A `PreBootstrapper` allows you to hook into the GWTP bootstrapping process right before it starts. This is particularly useful if you need something done before GWTP starts up. In general the use of a `Bootstrapper` is adviced but there are cases where that is not enough, for example when setting up an `UncaughtExceptionHandler` for [gwt-log](http://code.google.com/p/gwt-log/wiki/GettingStarted#Setup_an_UncaughtExceptionHandler).

* Example use of the @PreBoostrap class annotation. It is important to note that **no dependency injection** is provided for `PreBootstrapper`'s.
```java
@PreBoostrap
public class PreBoostrapperImpl implements PreBootstrapper {
    @Override
    public void onBootstrap() {
        GWT.setUncaughtExceptionHandler(new UncaughtExceptionHandler() {
            @Override
            public void onUncaughtException(final Throwable e) {
                Window.alert(e.getMessage());
            }
        }
    });
}
```

##@ProxyCodeSplitBundle
`ProviderBundle`'s are an advanced way to optimize [code splitting](http://code.google.com/webtoolkit/doc/latest/DevGuideCodeSplitting.html) in your application by bundling multiple presenters together. This can reduce round-trips with the server when using asynchronous presenters and may improve application performance.

For instance if the application has an admin section a normal user won't have access to there will be no reason to load it until it is needed. By using code splitting will allow initial javascript payload reduction and increase application load time making for a more enjoyable application. All you need to do is supply a string parameter to the `@ProxyCodeSplitBundle` annotation that identifies the bundle.

* Example use of the @ProxyCodeSplitBundle annotation. Setup the bundle. 
```java
@ProxyCodeSplitBundle("MyBundle1")
public interface MyProxy extends ProxyPlace<Presenter1>; {
}
```
* To keep your bundles in order an interface with all possible bundle id's can be created and than used with the `@ProxyCodeSplitBundle` annotation:
```java
public interface Bundles {
    String BUNDLE1 = "MyBundle1";
    String BUNDLE2 = "MyBundle2";
}

@ProxyCodeSplitBundle(Bundles.BUNDLE1)
public interface MyProxy extends ProxyPlace<Presenter1>; {
}
```

###Previous Version Code Splitting
With large bundles keeping all the id's and bundle sizes in order can be quite hard. That is why GWTP now generates bundles for you. Now the above annotations are available to help with this.

* `ProviderBundle`'s is used and created like this:
```java
public class MyPresenterBundle extends ProviderBundle {
   public final static int ID_PRESENTER1 = 0;
   public final static int ID_PRESENTER2 = 1;
   public final static int BUNDLE_SIZE = 2;

   @Inject
   MyPresenterBundle(Provider<Presenter1> presenter1Provider, Provider<Presenter2> presenter2Provider) {
     super(BUNDLE_SIZE);
     providers[ID_PRESENTER1] = presenter1Provider;
     providers[ID_PRESENTER2] = presenter2Provider;
   }
}
```
* After that the bundle can be used when declaring a proxy by using `@ProxyCodeSplitBundle`:
```java
@ProxyCodeSplitBundle(bundleClass = MyPresenterBundle.class, id = MyPresenterBundle.ID_PRESENTER1)
public interface MyProxy extends ProxyPlace<Presenter1>; {
}
```

##@TabInfo
Methods marked with `@TabInfo` now accept multiple parameters. Parameter types may include the Ginjector or any type that is provided by the Ginjector.

* Example use of @TabInfo annotation.
```java
@TabInfo(container = AdminPresenter.class)
static TabData getTabLabel(MyConstants constants, IsAdminGateKeeper gateKeeper) {
    return new TabDataExt(constants.admin(), 0, gateKeeper);
}
```

#FAQ

##Previous Versions
* Projects that update to GWTP 1.0 need to remove the following line from `Module.gwt.xml` files
```xml
<define-configuration-property name="gin.ginjector"
    is-multi-valued="false"/>
```
* if the default `EntryPoint` is used or `GWT.create(ApplicationController.class)` is called, any value set for `gin.ginjector` is disregarded and it is assumed that the Ginjector should be generated
* manual `ProviderBundle`'s may not be used in conjunction with the new bootstrapping process, generated `ProviderBundle`'s are mandatory
* generated `ProviderBundle`'s imply the use of the new bootstrapping process, they may not be used without a call to `GWT.create(ApplicationController.class)` or the default `EntryPoint`