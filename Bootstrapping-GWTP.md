<a id="top"></a>

* [Defining modules](#definingModules)
* [The default GWTP EntryPoint](#defaultEntryPoint)
* [Bootstrapping with the ApplicationController](#bootstrapping)
* [Using a Bootstrapper](#usingBootstrapper)
* [Using a PreBootstrapper](#usingPreBootstrapper)
* [ProviderBundle's](#providerBundles)
* [Using @TabInfo](#usingTabInfo)
* [Important notes](#importantNotes)

GWTP reduces the amount of code needed in order to get started with the MVP module.
The `Ginjector` and `ProviderBundle`'s are no longer required to be created and updated by hand, all you need to do is point GWTP to your [Gin](http://code.google.com/p/google-gin/) modules.

### Example
For simple examples you should have a look at our [sample-basic](https://github.com/ArcBees/GWTP-Samples/tree/master/gwtp-samples/gwtp-sample-basic) and [sample-tab](https://github.com/ArcBees/GWTP-Samples/tree/master/gwtp-samples/gwtp-sample-tab).

### Source Example
GWTP allows for a simpler application entry point configuration. This cuts out more application initialization boilerplate. Find this entry point use [here](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-basic/src/main/java/com/arcbees/project/Project.gwt.xml). 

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

## <a id="definingModules"></a>Defining modules

All the modules that your application requires have to be declared in your `Module.gwt.xml` file.
You do this by adding the following line:
```xml
<set-configuration-property name="gin.ginjector.modules"
    value="com.gwtplatform.samples.basic.client.gin.ClientModule"/>
```
Multiple modules can also be added:
```xml
<set-configuration-property name="gin.ginjector.modules"
    value="com.gwtplatform.samples.basic.client.gin.ClientModule"/>
<extend-configuration-property name="gin.ginjector.modules" 
    value="com.gwtplatform.dispatch.client.gin.DispatchAsyncModule"/>
```

[Back to top](#top)

## <a id="defaultEntryPoint"></a>The default GWTP EntryPoint
To make the automatic bootstrapping process even easier GWTP can make use of a default GWT `EntryPoint`.
In order to use it, you need to inherit from
```xml
<inherits name='com.gwtplatform.mvp.MvpWithEntryPoint'/>
```
instead of
```xml
<inherits name='com.gwtplatform.mvp.Mvp'/>
```
in your module's `*.gwt.xml` file. Now you don't need to declare an own `EntryPoint`.

[Back to top](#top)

## <a id="bootstrapping"></a>Bootstrapping with the ApplicationController
A GWTP application is usually bootstrapped by creating the Ginjector with a call to `GWT.create()`. After that the `DelayedBindRegistry` is initialized and finally a call to `PlaceManager.revealCurrentPlace()` is made:
 
```java
public void onModuleLoad() {
    ClientGinjector ginjector = GWT.create(ClientGinjector.class);
    DelayedBindRegistry.bind(ginjector);
    ginjector.getPlaceManager().revealCurrentPlace();
}
```

Starting with GWTP this gets even simpler, all you need to do is initialize the `ApplicationController`:
```java
private static final ApplicationController controller =
        GWT.create(ApplicationController.class);

public void onModuleLoad() {
    controller.init();
}
```
This is not needed when using the default GWTP `EntryPoint`. If your `EntryPoint` only has these few lines left you should consider using GWTP's default `EntryPoint`.

[Back to top](#top)

## <a id="usingBootstrapper"></a>Using a Bootstrapper
`Bootstrapper`'s are really useful if you want to do anything before the `PlaceManager` calls revealCurrentPlace(). By default, when you don't have any custom `Bootstrapper` defined, GWTP will simply use it's `DefaultBootstrapper` which does exactly that. If you don't want that to happen, you can provide a custom `Bootstrapper` by creating a class that implements the `Bootstrapper` interface and annotate it with `@Bootstrap`, GWTP will then substitute it's `DefaultBootstrapper` for your custom version. `Bootstrapper`'s can make use of [Gin's](http://code.google.com/p/google-gin/) dependency injection. Here's a simple example:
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

[Back to top](#top)

## <a id="usingPreBootstrapper"></a>Using a PreBootstrapper
A `PreBootstrapper` allows you to hook into the GWTP bootstrapping process right before it starts. This is particularly useful if you need something done before GWTP starts up. In general the use of a `Bootstrapper` is adviced but there are cases where that is not enough, for example when setting up an `UncaughtExceptionHandler` for [gwt-log](http://code.google.com/p/gwt-log/wiki/GettingStarted#Setup_an_UncaughtExceptionHandler).
**Important:** No dependency injection is provided for `PreBootstrapper`'s.
Here is a simple example:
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

[Back to top](#top)

## <a id="providerBundles"></a>ProviderBundle's
`ProviderBundle`'s are an advanced way to optimize [code splitting](http://code.google.com/webtoolkit/doc/latest/DevGuideCodeSplitting.html) in your application by bundling multiple presenters together. This can reduce round-trips with the server when using asynchronous presenters and may improve application performance.

If your application for example has a special interface for admins which normal user do not have access to than you can put all admin related presenters in one bundle. In turn the javascript download size for normal users is reduced and allows for a faster startup of the application, only users accessing the admin interface will download the AdminPresenterBundle.

Traditionally `ProviderBundle`'s had to be created by hand like so:
```java
public class MyPresenterBundle extends ProviderBundle {
   public final static int ID_PRESENTER1 = 0;
   public final static int ID_PRESENTER2 = 1;
   public final static int BUNDLE_SIZE = 2;

   @Inject
   MyPresenterBundle(Provider<Presenter1> presenter1Provider,
                     Provider<Presenter2> presenter2Provider) {
     super(BUNDLE_SIZE);
     providers[ID_PRESENTER1] = presenter1Provider;
     providers[ID_PRESENTER2] = presenter2Provider;
   }
}
```
After that the bundle can be used when declaring a proxy by using `@ProxyCodeSplitBundle`:
```java
@ProxyCodeSplitBundle(bundleClass = MyPresenterBundle.class,
        id = MyPresenterBundle.ID_PRESENTER1)
public interface MyProxy extends ProxyPlace<Presenter1>; {
}
```

With large bundles keeping all the id's and bundle sizes in order can be quite hard. That is why GWTP now generates bundles for you. All you need to do is supply a string parameter to the `@ProxyCodeSplitBundle` annotation that identifies the bundle:
```java
@ProxyCodeSplitBundle("MyBundle1")
public interface MyProxy extends ProxyPlace<Presenter1>; {
}
```
To keep your bundles in order an interface with all possible bundle id's can be created and than used with the `@ProxyCodeSplitBundle` annotation:
```java
public interface Bundles {
    String BUNDLE1 = "MyBundle1";
    String BUNDLE2 = "MyBundle2";
}

@ProxyCodeSplitBundle(Bundles.BUNDLE1)
public interface MyProxy extends ProxyPlace<Presenter1>; {
}
```

[Back to top](#top)

## <a id="usingTabInfo"></a>Using @TabInfo
Methods marked with `@TabInfo` now accept multiple parameters. Parameter types may include your Ginjector or any type that is provided by the Ginjector.

```java
@TabInfo(container = AdminPresenter.class)
static TabData getTabLabel(MyConstants constants,
        IsAdminGateKeeper gateKeeper) {
    return new TabDataExt(constants.admin(), 0, gateKeeper);
}
```

[Back to top](#top)

## <a id="importantNotes"></a>Important notes
* Projects that update to GWTP 1.0 need to remove the following line from `Module.gwt.xml` files
```xml
<define-configuration-property name="gin.ginjector"
    is-multi-valued="false"/>
```
* if the default `EntryPoint` is used or `GWT.create(ApplicationController.class)` is called, any value set for `gin.ginjector` is disregarded and it is assumed that the Ginjector should be generated
* manual `ProviderBundle`'s may not be used in conjunction with the new bootstrapping process, generated `ProviderBundle`'s are mandatory
* generated `ProviderBundle`'s imply the use of the new bootstrapping process, they may not be used without a call to `GWT.create(ApplicationController.class)` or the default `EntryPoint`

[Back to top](#top)