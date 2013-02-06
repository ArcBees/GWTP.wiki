Blocking some presenters using a Gatekeeper. 

* Setup example of a gatekeeper:
```java
@Singleton
public class LoggedInGatekeeper implements Gatekeeper {  
  private final CurrentUser currentUser;

  @Inject
  public LoggedInGatekeeper(final CurrentUser currentUser) {
    this.currentUser = currentUser;
  }

  @Override
  public boolean canReveal() {
    return currentUser.isLoggedIn();
  }
}
```

* Use of the gatekeeper by specifying `@UseGatekeeper(LoggedInGatekeeper.class)` annotation on the presenter proxy.
```java
@ProxyCodeSplit
@NameToken("userSettings")
@UseGatekeeper(LoggedInGatekeeper.class)
public interface MyProxy extends ProxyPlace<MainPagePresenter> {}
```