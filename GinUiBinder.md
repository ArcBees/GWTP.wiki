If, like me:
* You like Google Gin
* You like injecting dependencies into your custom composites
* You love declaring your widgets in UiBinder

then GWTP has something for you! GinUiBinder allows you to instatiate your custom, Gin-powered widgets into UiBinder easily.

## Disclaimer

GinUiBinder is a feature that has been around since ages in GWTP but that has never been documented. This feature let you use widgets inside your UiBinder without using @UiField(provided = true). This is only works on widgets that use @Inject.

This feature is highly unstable as we hack our way through UiBinder. Each time that a new release of GWT is out, there's a hight possibility that the tool will be broken. There's no backward compatibility as well, you will have to both update GWT and GWTP to the most recent version to be able to use this feature continuously.

## Quick setup
There's only three things to do in order to use this feature.

First, you must add this line as the first one in your gwt.xml:
```xml
 <inherits name="com.google.gwt.uibinder.GinUiBinder"/>
```

Then you must add a Ginjector extension to you gwt.xml to add every single type that will be injected in UiBinders:
```xml
    <extend-configuration-property name="gin.ginjector.extensions"
                                   value="com.gwtplatform.carstore.client.gin.MyGinjector"/>
```

And finally, you must add the type you want to your Ginjector extension:
```java
public interface MyGinjector extends Ginjector {
    CarPropertiesEditor getPropertiesEditor();
}
```

## Why it's cool
Let's define our own Gin-powered composite, for example:

```java
import com.myproject.client.SharingService;
import com.myproject.client.TwitterUrlBuilder;
import com.myproject.client.UrlBuilderFactory;

public class TwitterShareButton extends Composite {
    interface Binder extends UiBinder<InlineHyperlink, TwitterShareButton> {
    }

    @UiField
    InlineHyperlink shareLink;

    private final SharingService sharingService;
    private TwitterUrlBuilder twitterUrlBuilder;

    @Inject
    public TwitterShareButton(Binder binder,
                              UrlBuilderFactory urlBuilderFactory,
                              SharingService sharingService) {
        this.sharingService = sharingService;

        initWidget(binder.createAndBindUi(this));

        twitterUrlBuilder = urlBuilderFactory.createTwitterUrlBuilder();
    }

    public void setTweet(String tweet) {
        twitterUrlBuilder.setTweet(tweet);
    }

    @UiHandler("shareLink")
    public void handleClick(ClickEvent event) {
        sharingService.share(twitterUrlBuilder);
    }
}
```
Notice how `TwitterShareButton` makes extensive use of Gin-managed dependency injection? Of course, `Binder`, `UrlBuilderFactory` and `SharingService` must be resolved by Gin in order to instantiate `TwitterShareButton` properly.

Without GinUiBinder, we'll have to declare our instance of `TwitterShareButton` in `ParentWidget` like this:
```html
<ui:UiBinder xmlns:ui='urn:ui:com.google.gwt.uibinder'
             xmlns:g='urn:import:com.google.gwt.user.client.ui'
             xmlns:share='urn:import:com.myproject.client.api.share.button'>
    <g:HTMLPanel>
        <share:TwitterShareButton tweet="@ArcBees GinUiBinder is #awesome!" ui:field="twitterShareBtn"/>
    </g:HTMLPanel>
</ui:UiBinder>
```
And here's `ParentWidget`'s code:
```
public class ParentWidget extends ViewImpl implements HeaderPresenter.MyView {
    interface Binder extends UiBinder<Widget, ParentWidget> {
    }

    @UiField(provided = true) // this ...
    TwitterShareButton twitterShareButton;

    @Inject
    ParentWidget(Binder uiBinder, 
                 TwitterShareButton twitterShareButton) {
        this.twitterShareButton = twitterShareButton; // and this is required!

        initWidget(uiBinder.createAndBindUi(this));
    }
}
```
With UiBinder, we'll get rid of the reference to TwitterShareButton that is shared between the UiBinder and the view. This will allow us to remove the `ui:field` tag in the UiBinder:
```html
<ui:UiBinder xmlns:ui='urn:ui:com.google.gwt.uibinder'
             xmlns:g='urn:import:com.google.gwt.user.client.ui'
             xmlns:share='urn:import:com.myproject.client.api.share.button'>
    <g:HTMLPanel>
        <share:TwitterShareButton tweet="@ArcBees GinUiBinder is #awesome!"/> <!-- No more ui:field, yay! -->
    </g:HTMLPanel>
</ui:UiBinder>
```

and to remove the `(provided = true)` parameter in the `@UiField` annotation and the `TwitterShareButton` field initialization before binding the ui:

```
public class ParentWidget extends ViewImpl implements HeaderPresenter.MyView {
    interface Binder extends UiBinder<Widget, ParentWidget> {
    }

    @UiField // ah, this is better!
    TwitterShareButton twitterShareButton;

    @Inject
    ParentWidget(Binder uiBinder) {
        initWidget(uiBinder.createAndBindUi(this)); // phew, no more pesky initializations!
    }
}
```

## How to use it
1. Make sure GWTP is in your classpath ***before*** GWT. If you use Maven, make sure the GWTP dependencies are declare ***before*** GWT dependencies in your pom.xml
2. Inherit the GinUiBinder GWT module. Add this to your GWT module: 
```xml
<inherits name="com.google.gwt.uibinder.GinUiBinder"/>
```
3. Create a custom Ginjector that defines one interface method for each of your custom composites:
```java
public interface MyGinjector extends Ginjector {
    TwitterShareButton getTwitterShareButton();
}
```
4. Extend property `gin.ginjector.extensions` with your custom Ginjector. In your GWT module file, add:
```xml
<extend-configuration-property name="gin.ginjector.extensions"
                               value="com.myproject.client.gin.MyGinjector"/>
```

## Important Note
This feature overrides GWT default behavior and each time there's a new version of GWT a new version of this feature must be released and cannot be backward compatible.

You must both keep the latest GWT and latest GWTP if you want to keep this feature.