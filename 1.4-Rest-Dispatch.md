REST Dispatch is an **experimental feature** introduced in GWTP 1.0. It allows your client code to send HTTP requests in a REST fashion to any server through a syntax similar to the one being used by [[RPC Dispatch]].

*Currently, only JSON serialization is supported!*

##Reference
Many example snippets are taken from the [Car Store](https://github.com/ArcBees/GWTP/tree/master/gwtp-carstore), a sample project used for integration tests within GWTP.

The serialization depends on the [gwt-jackson](https://github.com/nmorel/gwt-jackson) project. Whenever you create a DTO, you can use the [Jackson 2 annotations](https://github.com/FasterXML/jackson-annotations) to configure the serialization process!

##Setup
Setting up your application to use REST Dispatch requires a few steps:

###Add REST Dispatch to your maven configuration
To access the REST Dispatch classes, you need to add the following dependency to your pom file.
```xml
<dependency>
    <groupId>com.gwtplatform</groupId>
    <artifactId>gwtp-dispatch-rest</artifactId>
    <version>1.2</version>
    <scope>provided</scope>
</dependency>
```

###Add REST Dispatch to your GWT module
You need to add an inherits clause to your project's **gwt.xml** file
```xml
<inherits name="com.gwtplatform.dispatch.rest.DispatchRest"/>
```

**Important Notes**
* If you use `<inherits name="com.gwtplatform.mvp.MvpWithFormFactor" />` or `<inherits name="com.gwtplatform.mvp.MvpWithEntryPoint" />`
The inherits for DispatchRest **needs** to be **before** the MvpWith* inherits
```xml
<inherits name="com.gwtplatform.dispatch.rest.DispatchRest"/>
<inherits name="com.gwtplatform.mvp.MvpWithFormFactor" />
```
* If you are using a generated GINjector and have something similar to
```xml
<set-configuration-property name="gin.ginjector.modules"
                            value="com.gwtplatform.carstore.client.gin.SharedModule"/>
```
You need to change `set-configuration-property` to `extend-configuration-property`

### Installing with your own Ginjector
When you are using your own Ginjector (not generated with GWTP), you need to have
```
@GinModules(value = {MyModule1.class, MyModule2.class}, properties = {"gin.ginjector.modules"})
public interface MyGinjector extends Ginjector {
    RestDispatch getRestDispatch();

    /* Add your services extending RestService here */
}
```
This will ensure that the GWTP gin modules are installed

###Install the REST Dispatch module
To ensure the REST Dispatch can work properly, you need to install the `RestDispatchAsyncModule` in your Gin module as well as bind `RestApplicationPath` to your server API end-point.
```java
public class DispatchModule extends AbstractGinModule {
    @Override
    protected void configure() {
        RestDispatchAsyncModule.Builder dispatchBuilder = 
                new RestDispatchAsyncModule.Builder();
        install(dispatchBuilder.build());

        bindConstant().annotatedWith(RestApplicationPath.class).to("/api/v1");   
    }
}
```

The `RestDispatchAsyncModule.Builder` can accept the following configuration properties:
* `addGlobalHeaderParam`: See [[Global Parameters|Rest-Dispatch#wiki-global-parameters]]
* `addGlobalQueryParam`: See [[Global Parameters|Rest-Dispatch#wiki-global-parameters]]
* `clientActionHandlerRegistry`: See [[Client Action Handlers]]
* `exceptionHandler`: See [[Exception Handler]]
* `requestTimeout`: The number of milliseconds to wait for a request to complete before throwing an exception. Defaults to *no timeout (0)*.
* `serialization`: The serialization implementation to use. Defaults to *JsonSerialization*.
* `sessionAccessorType`: The class used to retrieve the value of your security cookie. Defaults to *DefaultSecurityCookieAccessor*.
* `xsrfTokenHeaderName`: See [[CSRF Protection|Rest-Dispatch#wiki-csrf-protection]].

## Use REST Dispatch
REST Dispatch uses the same interfaces than [[RPC Dispatch]] whenever it is possible. When it comes to write services and actions, the REST Dispatch tries to reduce the amount of boilerplate required by doing code generation. The customization is done through interfaces and annotations. The REST specifics are configured by using [JSR 311 annotations](https://jsr311.java.net/nonav/releases/1.0/javax/ws/rs/package-summary.html).

###Write services and actions
*See files under [com.gwtplatform.carstore.client.rest](https://github.com/ArcBees/GWTP/blob/master/gwtp-carstore/src/main/java/com/gwtplatform/carstore/client/rest/) for REST service examples.*

####Services
Within REST Dispatch, services are considered to be like *action factories*. They also are bound as singletons through Gin.

You can create REST Services by following the steps below:
* All REST services must be interfaces and implement `RestService`.
* You can annotate your service with `@Path`. All actions under this service will be prepended with this path. If you don't provide a path, the application path provided in your Gin module will be used as the root for this service.
* All methods must return either `RestService` implementations or `RestAction<R>`.

####Actions
In [[RPC Dispatch]], you needed to create custom implementations for every single action. In REST Dispatch, your service must directly return the `RestAction<R>` interface and your action will be generated at compile-time. `R` is your result type and can be of any type, as long as it can be serialized. If your API call does not return any result, you can use `Void`.

Following the steps below, you can create and customize your actions:
* All methods can be annotated by `@Path("/anypath/{pathparam}")`. The string parameter will be appended to your service's path. You can optionally specify path parameters by enclosing them between `{`*curly braces*`}`.

* The HTTP Method is specified by annotating your method with the annotations provided by JSR 311. REST Dispatch currently supports `@GET`, `@PUT`, `@POST`, `@DELETE` and `@HEAD`.

* For all the supported HTTP methods, you can use one or many of the following annotations:
    * The result is specified in the `Action`'s generic. The following example will deserialize the response and give you a `List<Car>` instance.
    ```java
    RestAction<List<Car>> getCars();
    ```
    * You can specify specific header parameters via the `@HeaderParam` annotation. The following example will send the Pragma header along with any value you specify at runtime.
    ```java
    RestAction<List<Car>> getCars(@HeaderParam("Pragma") String pragma);
    ```
    * You can add query parameters to your request URI via the `@QueryParam` annotation. The following example will create and send the request to a URI with the start and length parameters (`?start=3&length=25`).
    ```java
    RestAction<List<Car>> getCars(@QueryParam("start") int start,
            @QueryParam("length") int length);
    ```
    * You can add path parameters to your request URI via the `@PathParam` annotation. Your path must contain a parameter identical (case-sensitive) to the one parameterizing `@PathParam`. The following example will replace the `{id}` parameter in your path by the specified id (`/cars/5`).
    ```java
    RestAction<Car> getCar(@PathParam("id") int id);
    ```

* Additionally, for `@PUT` or `@POST`, you can use either of these parameters, but **not both**:
    * You can add multiple parameters annotated with `@FormParam`. The request body will then be formatted like a query string would be. The following example will output this request body: `username=admin&amp;password=s3cr3t`.
    ```java
    RestAction<LoginResult> login(@FormParam("username") String username,
            @FormParam("password") String password);
    ```
    * Or you can provide a single object without any annotation and it will be serialized and sent as your request body.
        It must match the following rules to be considered your request body:
        + This parameter can be at any position.
        + There must be only one request body (so *only one* parameter without annotations).
        + It must not be annotated by any of the previous annotations.
        + It must not be combined with any `@FormParam`.
    ```java
    RestAction<Car> saveCar(@PathParam("id") int id, Car car);
    ```

####Sub-Services
If a service returns a `RestService` implementation, then this service will be generated as a sub-resource. Methods returning a service accept the same annotations than methods returning actions: they will be carried to the grand-(*grand-...*)child actions.

###Use your REST services
Using your services is probably the most straight-forward step:

1. You need to inject both `RestDispatch` and your service.
    ```java
    @Inject
    CarPresenter(RestDispatch dispatcher, CarService carService) {
        /*  Assign to fields */
    }
    ```

2. Call the dispatcher `execute()` method by providing an action instance from your service and a custom callback. ie:
    ```java
    dispatcher.execute(carId, carService.save(car), new AsyncCallback<Car>() {
        @Override
        public void onSuccess(Car car) {
               onCarSaved(car);
        }
    });
    ```

    Additionally, you can retrieve the raw [Response](http://www.gwtproject.org/javadoc/latest/com/google/gwt/http/client/Response.html) object received from the server. To do so, use `RestCallback` instead of `AsyncCallback`. It will force the `setResponse` method to be implemented. This method will be called before `onSuccess` and `onFailure`. Your service call would then look like:
    ```java
    dispatcher.execute(carId, carService.save(car), new RestCallback<Car>() {
        @Override
        public void setResponse(Response response) {
            logger.debug("Response received > "+ response.getStatusCode() + ": "+ response.getStatusText());
        }

        @Override
        public void onSuccess(Car car) {
            onCarSaved(car);
        }
    });
    ```

## CSRF Protection
Rest-Dispatch offers a built-in way to secure your server calls from CSRF attacks through a security cookie. To enable CSRF protection, you must bind `@SecurityCookie` to the cookie name used to transport your security token.

The second configurable option is *xsrfTokenHeaderName*. It allows you to change the header used to transport your security token. The default value is **X-CSRF-Token**.

For example
```java
protected GinModule extends AbstractGinModule {
    @Override
    protected void configure() {
        install(new RestDispatchAsyncModuleBuilder()
                .xsrfTokenHeaderName("Protection-Token")
                .build());
        bindConstant().annotatedWith(SecurityCookie.class).to("JSESSIONID");
    }
}

public interface MyService extends RestService {
    @GET
    RestAction<MyPojo> getMe();

    @NoXsrfHeader
    DetailsService details();
}
```
will send add this header for every `getMe()` request sent to the server: `Protection-Token: value_stored_in_jsessionid`.

You can also disable CSRF protection for specific actions or services by using `@NoXsrfHeader`. In the example above, all requests sent after calling `details()` will not include the CSRF protection header. This interface can be applied to services, sub-service methods and action methods.

You can read [[CSRF Protection]] for more details.

## Global Parameters
If you have header or query parameters you wish to add to every requests, you can save up on the boilerplate by configuring them through `RestDispatchAsyncModuleBuilder.addGlobalHeaderParam(String key)` and `RestDispatchAsyncModuleBuilder.addGlobalQueryParam(String key)`.

The builder also makes it possible to specify to which HTTP methods the configured parameter should be attached.

For example
```java
public class SharedModule extends AbstractPresenterModule {
    @Override
    protected void configure() {
        install(new RestDispatchAsyncModuleBuilder()
                .addGlobalHeaderParam("Pragma")
                    .toHttpMethods(DELETE, POST, PUT)
                    .withValue("NoCache")
                .addGlobalQueryParam("format")
                    .toHttpMethods(GET)
                    .withValue("xml")
                .build());
    }
}
```
would configure the header `Pragma: Nocache` for all DELETE, POST and PUT requests and the query string `format=xml` for all GET requests.

## Extension Points
There are some extension points available through the dispatch code. You should not need them unless you have a very specific use case. If you do, feel free to browse the code: many classes are extendable and have protected methods that you can override to extend their functionality.