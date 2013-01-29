It's often useful to register part of the state of a presenter in the URL, so that a bookmark or navigation can return to the presenter in that given state. GWTP offers native support for such parameters which, by default, will lead to URLs looking like this: http://phone.com#!search;q=iphone

##Using URL Parameters
When the PlaceManager navigates to the presenter the prepareFromRequest(PlaceRequest request) is called. This is the time to get the url parameters.

* Example
```
@Override
public void prepareFromRequest(PlaceRequest request) {
  super.prepareFromRequest(request);
  String id = request.getParameter("id", "");
}
```