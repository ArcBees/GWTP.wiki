About the PlaceManager...

#Setup

##Initializing PlaceManager
Bind the PlaceManager

#Annotations

##@DefaultPlace

##@ErrorPlace

##@UnauthorizedPlace

#Presenter Calls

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