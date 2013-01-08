GWTP 1.0 reduces the amount of code needed in order to get started with the MVP module.
The Ginjector and `ProviderBundle`'s are no longer required to be created and updated by hand, all you need to do is point GWTP to your [Gin](http://code.google.com/p/google-gin/) modules.

## Defining modules

All the modules that your application requires have to be declared in your `Module.gwt.xml` file.
You do this by adding the following line:
```xml
<set-configuration-property name="gin.ginjector.modules"
                            value="com.gwtplatform.samples.basic.client.gin.ClientModule"/>
```
Multiple modules may be added separated by a comma:
```xml
<set-configuration-property name="gin.ginjector.modules"                               
                            value="com.gwtplatform.samples.basic.client.gin.ClientModule,
                                   com.gwtplatform.dispatch.client.gin.DispatchAsyncModule"/>
```

## Bootstrapping with the `ApplicationController`
A GWTP application is usually bootstrapped by creating the Ginjector with a call to `GWT.create()`. After that the `DelayedBindRegistry` is initialized and finally a call to `PlaceManager.revealCurrentPlace()` is made:
 
```java
public void onModuleLoad() {
    ClientGinjector ginjector = GWT.create(ClientGinjector.class);
    DelayedBindRegistry.bind(ginjector);
    ginjector.getPlaceManager().revealCurrentPlace();
}
```

Starting with GWTP 1.0 this gets even simpler, all you need to do is initialize the `ApplicationController`:
```java
private static ApplicationController controller = GWT.create(ApplicationController.class);
public void onModuleLoad() {
    controller.init();
}
```

## Generating `ProviderBundle`'s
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
@ProxyCodeSplitBundle(bundleClass = MyPresenterBundle.class, id = MyPresenterBundle.ID_PRESENTER1)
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

## Using `@TabInfo`
Methods marked with `@TabInfo` now accept multiple parameters. Parameter types may include your Ginjector or any type that is provided by the Ginjector.

```java
@TabInfo(container = AdminPresenter.class)
static TabData getTabLabel(MyConstants constants, IsAdminGateKeeper gateKeeper) {
   return new TabDataExt(constants.admin(), 0, gateKeeper);
}
```

## Using a Bootstrapper
Bootstrapper are really useful if you want to do anything before the PlaceManager calls revealCurrentPlace(). By default, when you don't have any Bootstrapper, that's what GWTP will try to achieve while using to application controller. If you don't want that to happen, you only have to create a class that implements Bootstrapper, then annotate it with IsTheBootstrapper. No further bindings needed. Here's a simple example:
```java
@IsTheBoostrapper
public class BoostrapperImpl implements Bootstrapper {
    private final PlaceManager placeManager;

    @Inject
    public BoostrapperImpl(PlaceManager placeManager) {
        this.placeManager = placeManager;
    }

    @Override
    public void init() {
        placeManager.revealCurrentPlace();
    }
}
```

## Important notes
* Projects that update to GWTP 1.0 need to remove the following line from `Module.gwt.xml` files
```xml
<define-configuration-property name="gin.ginjector" is-multi-valued="false"/>
```
* if `GWT.create(ApplicationController.class)` is called, any value set for `gin.ginjector` is disregarded and it is assumed that the Ginjector should be generated
* manual `ProviderBundle`'s may not be used in conjunction with the new bootstrapping process, generated `ProviderBundle`'s are mandatory
* generated `ProviderBundle`'s imply the use of the new the new bootstrapping process, they may not be used without a call to `GWT.create(ApplicationController.class)`