Presenters in GWTP have a concept of slots. Slots are basically placeholder where you put the child presenters associated to that parent presenter. GWTP is using setInSlot in it's hierarchy while revealing the presenters and a recursive strategy is used to call each lifecycle methods in the nested presenters hierarchy defined.

##Adding a presenter through setInSlot(presenter)
setInSlot is a method used by GWTP in it's lifecycle to set the widget hierarchy that has to be shown to the user. Each time setInSlot is called, it will replace the previous presenter that was assigned to that slot. When a presenter is "replaced", it means that it's removed from the presenter child hierarchy and no lifecycle methods will be called on this removed presenter.

```java
@Override
public void setInSlot(Object slot, Widget content) {
  if (slot == HomePagePresenter.Type_MyItems) {
    panel.setWidget(content);
  } else {
    super.setInSlot(slot, content);
  }
}
```

##Clearing a Presenter's Slot using clearSlot
If you want to clear a child or nested presenter call clearSlot(slot). Remember that calling clearSlot will in turn call setInSlot in your view with a "null" content. This will allow you to remove the widget from a specific panel that is coupled with a slot.

clearSlot is rarely used and ask yourself the question if the scenario you're in isn't something where a addToSlot and removeFromSlot would be more appropriate
 
