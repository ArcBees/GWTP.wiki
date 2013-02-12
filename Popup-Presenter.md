A popup presenter is a popup panel or dialog that will overlay the document. 

##Reference
* [Popup Presenter Example](https://github.com/ArcBees/GWTP-Samples/tree/master/gwtp-samples/gwtp-sample-tab/src/main/java/com/gwtplatform/samples/tab/client/application/infopopup)
* [Add Popup Presenter](https://github.com/ArcBees/GWTP-Samples/blob/master/gwtp-samples/gwtp-sample-tab/src/main/java/com/gwtplatform/samples/tab/client/application/globaldialog/GlobalDialogSubTabPresenter.java#L79)

##addToPopupSlot(popupPresenter) Use
The Popup Presenter skips the view's slot methods all together. When it is used it adds directly to the DOM and requests displays in the center or location selected.

* Example of rendering a popup presenter.
```java
addToPopupSlot(popupPresenter);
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