#Clearing a Presenter's Slot
If you want to clear a child or nested presenter call cearSlot(slot). 
 
##Presenter
In the presenter call clearSlot(slot). This will clear the nested presenter(s) and then call setInSlot(slot, content) but the content will be null which will allow you to detect that in the view and use it. 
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