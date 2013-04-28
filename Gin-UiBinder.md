## FEATURE NOT MERGED YET : https://github.com/ArcBees/GWTP/pull/240 

Using a widget that uses dependency injection in UiBinder can't be achieved simply. The common strategy is to use `@UiField(provided = true)` inject the widget in the view then assign the field before calling `.createAndBindUi(this)`.

GinUiBinder has been made exactly for that usage.

The first step is to inherits GinUiBinder in your .gwt.xml file:
`<inherits name="com.google.gwt.uibinder.GinUiBinder" />`
make sure that `<artifactId>gwtp-mvp-client</artifactId>` is defined before GWT in your pom (or your classpath).

Then doing something like:
```
<c:CarPropertiesEditor ui:field="carProperties"/>
```

and having:
```java
    @Inject
    CarPropertiesEditor(Binder uiBinder) {
```

As constructor can be done without using the old `@UiField(provided = true)` trick.

## Important note
This feature overrides GWT default behavior and each time there's a new version of GWT a new version of this feature must be released and cannot be backward compatible.

You must both keep the latest GWT and latest GWTP if you want to keep this feature.