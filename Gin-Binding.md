Using Gin dependency injection allows for a nice loosely decoupled application.

## AbstractPresenterModule
Notice how the presenter knows nothing about its view's implementation. This is deliberate as it promotes a loosely coupled architecture. It also means that you have to bind things together. This is achieved via dependency injection using google-gin.

* The bindings need to appear in a class inheriting from AbstractPresenterModule. Here are the bindings you will need for our example:
```java
public class MyModule extends AbstractPresenterModule {
  @Override
  protected void configure() {
    bindPresenter(MainPagePresenter.class, 
        MainPagePresenter.MyView.class, 
        MainPageView.class, 
        MainPagePresenter.MyProxy.class);
  }
}
```