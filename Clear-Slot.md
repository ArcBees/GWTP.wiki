#Clearing a Slot

 
##Presenter
In the presenter call clearSlot(slot). This will clear the presenters and then call setInSlot(slot, content) in the view and and the view can use that to clear the items. 
```
clearSlot(TYPE_MyItems);
```

##View
And in the view, override the setInSlot(object, content). Once clearSlot finishes with clearing the presenters it will call this.

```
@Override
public void setInSlot(Object slot, Widget content) {
  if (slot == HomePagePresenter.Type_MyItems && content == null) {
    panel.clear(); 
  } else if (slot == HomePagePresenter.Type_MyItems) {
    panel.setWidget(content);
  } else {
    super.setInSlot(slot, content);
  }
}
```