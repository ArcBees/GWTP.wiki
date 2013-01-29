This describes the Presenter's lifecycle. Five lifecycle events occur during the lifecycle of the presenter onBind(), onUnbind(), onReveal(), onHide() and onReset(). While the prepareFromRequest() is not a lifecycle event, it is related to the Presenter in that it is called when the Presenter navigates to it. 

##onBind
When the presenter is bound the onBind() is called. This is a great place to register handlers and initialize anything expensive in this lifecycle.  

* Example:
```
@Override
protected void onBind() {
  super.onBind();
  //... do something in presenter
}
```

##onUnbind
When the Presenter's unbound the onUnbind() is called. This is a good place to do some object house cleaning if needed. 

* Example:
```
@Override
protected void onUnbind() {
  super.onUnbind();
  //... do something in presenter
}
```

##onReveal
When the Presenter is about to be revealed the onReveal() is called. Another way to describe this is when the Presenter is about to be displayed this is called. 

* Example:
```
@Override
protected void onReveal() {
  super.onReveal();
  //... do something in presenter
}
```

##onHide
When the Presenter is about to be hidden the onHide() is called.

* Example:
```
@Override
protected void onHide() {
  super.onHide();
  //... do something in presenter
}
```

##onReset
When any Presenter with in the Presenter's hierarchy has used onReveal() the onReset() is called on the entire hierarchy of the presenter. 

* Example:
```
@Override
protected void onReset() {
  super.onReset();
  //... do something in presenter
}
```

#Related Presenter Calls

##prepareFromRequest
When the PlaceManager navigates to the presenter the prepareFromRequest(PlaceRequest request) is called. 

* Example
```
@Override
public void prepareFromRequest(PlaceRequest request) {
  super.prepareFromRequest(request);
  String id = request.getParameter("id", "");
}
```