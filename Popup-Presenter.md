A popup presenter is a popup panel or dialog that will overlay the document. 

GWTP has native support for dialog boxes and popup panels that follows an MVP architecture. Simply create a PresenterWidget and a View for your dialog box then you can use the addToPopupSlot method of PresenterWidget to create a local popup, or fire the RevealRootPopupContentEvent to create an application wide popup. The first version will be hidden and redisplayed whenever it's parent presenter is. The second one will be displayed even after navigation. For more examples, look at tabsample.

Popup PresenterWidgets receive all the standard lifecycle calls (although they usually won't receive the call to onReset() when they are first added, as documented in addToPopupSlot). Moreover, dialog boxes are automatically hidden if the user navigates away from the page. You can decide to close them permanently or show them automatically when the user comes back.

##Reference
* [Popup Presenter Example](https://github.com/ArcBees/GWTP-Samples/tree/master/gwtp-samples/gwtp-sample-tab/src/main/java/com/gwtplatform/samples/tab/client/application/infopopup)
* [Add Popup Presenter](https://github.com/ArcBees/GWTP-Samples/blob/master/gwtp-samples/gwtp-sample-tab/src/main/java/com/gwtplatform/samples/tab/client/application/globaldialog/GlobalDialogSubTabPresenter.java#L79)

##Display a Popup Presenter
The Popup Presenter skips the view's slot methods all together. When it is used it adds directly to the DOM and requests displays in the center or location selected.

* Example of rendering a popup presenter.
```java
addToPopupSlot(popupPresenter);
```

* Removing a popup presenter. Calling this method will hide the popup presenter and remove it from the calling presenter.
```java
removeFromPopupSlot(popupPresenter);
```

#Create a Popup Presenter

##Presenter
```java
public class InfoPopupPresenterWidget extends PresenterWidget<InfoPopupPresenterWidget.MyView> {
    /**
     * {@link InfoPopupPresenterWidget}'s view.
     */
    public interface MyView extends PopupView {
    }

    @Inject
    public InfoPopupPresenterWidget(final EventBus eventBus, final MyView view) {
        super(eventBus, view);
    }
}
```

##View
The view extends `PopupViewImpl` or `PopupViewWithUiHandlers<PresentersUiHandlers>`.

```java
public class InfoPopupView extends PopupViewImpl implements InfoPopupPresenterWidget.MyView {
    public interface Binder extends UiBinder<PopupPanel, InfoPopupView> {
    }

    @Inject
    public InfoPopupView(Binder uiBinder, EventBus eventBus) {
        super(eventBus);
        
        initWidget(uiBinder.createAndBindUi(this));
    }
}
```

##UiBinder
```xml
<!DOCTYPE ui:UiBinder SYSTEM "http://dl.google.com/gwt/DTD/xhtml.ent">
<ui:UiBinder xmlns:ui="urn:ui:com.google.gwt.uibinder" xmlns:g="urn:import:com.google.gwt.user.client.ui">
    <ui:style>
        .popup {
            background-color: aqua;
            border: 3px double black;
            padding: 0 15px;
        }
    </ui:style>

    <g:PopupPanel autoHideOnHistoryEventsEnabled="true" autoHideEnabled="true" styleName="{style.popup}">
    </g:PopupPanel>
</ui:UiBinder> 
```