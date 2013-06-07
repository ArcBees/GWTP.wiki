If:
* You like Google Gin
* You like injecting dependencies into your custom composites
* You love declaring your widgets in UiBinder

Then GWTP has something for you! GinUiBinder allows you to instatiate your custom, Gin-powered widgets into UiBinder easily.
Let's have this class, for example:

```java
import javax.inject.Inject;

import com.google.gwt.event.dom.client.ClickEvent;
import com.google.gwt.uibinder.client.UiBinder;
import com.google.gwt.uibinder.client.UiField;
import com.google.gwt.uibinder.client.UiHandler;
import com.google.gwt.user.client.ui.Composite;
import com.google.gwt.user.client.ui.InlineHyperlink;
import com.myproject.client.api.share.SharingService;
import com.myproject.client.api.share.urlbuilder.TwitterUrlBuilder;
import com.myproject.client.api.share.urlbuilder.UrlBuilderFactory;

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