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