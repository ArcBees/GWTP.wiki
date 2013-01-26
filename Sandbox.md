##Getting Started
This covers simple project creation from Archetype and setting up a basic MVP. 

##Project Creation
Project creation can be started by using a Maven Archetype to generate a project from a template. 

* Start by editing two of the Archetype creation attributes below. 
* Rename `com.projectname` to the domain of choice. 
* Rename `new-project-name` to the project name desired. (This has nothing to do with the GWT module name.)
* Run the maven command like the code below this in the terminal or console on your operating system.
* Find more Archetype choices [here](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes) which has a few different configurations to start from.
```
mvn archetype:generate -DarchetypeGroupId=com.arcbees.archetypes \
-DarchetypeRepository=https://oss.sonatype.org/content/repositories/snapshots/ \
-DarchetypeArtifactId=gwtp-appengine-basic-archetype \
-DarchetypeVersion=1.0-SNAPSHOT \
-DgroupId=com.projectname \
-DartifactId=new-project-name
```

##IDE Project Import
Choose an IDE to import the Maven project for easy modification and debugging.

* Import the created project into an IDE.
  * [IntelliJ IDEA Import Instructions](http://c.gwt-examples.com/home/maven/ide-import/intellij-idea)
  * [Eclipse Import Instructions](http://c.gwt-examples.com/home/maven/ide-import/eclipse)
* Once the project is imported, be sure to setup the debugger and test it runs in hosted mode.

##Creating an MVP
A typical view consists around 2 classes, 1 UiBinder and maybe one gin module. 
* A package might look something like [this](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes/gwtp-appengine-basic/src/main/java/com/arcbees/myproject/client/application/home):
```
// com.arcbees.myproject.client.application.home
HomeModule.java
HomePagePresenter.java
HomePageView.java
HomePageView.ui.xml
```

###Creating a View
A view is considered to be a place or page in which a user can go in the application. Creating a view takes 3 parts or Presenter-Proxy-View triplet. In this example I'll reference the classes from the created Archetype. [Source Reference](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes/gwtp-appengine-basic/src/main/java/com/arcbees/myproject/client/application/home)

* Start by creating the UiBinder [HomePageView.ui.xml](https://github.com/ArcBees/ArcBees-tools/tree/master/archetypes/gwtp-appengine-basic/src/main/java/com/arcbees/myproject/client/application/home) resource for the widget.
```
<!-- HomePageView.ui.xml -->
<ui:UiBinder xmlns:ui='urn:ui:com.google.gwt.uibinder'
             xmlns:g='urn:import:com.google.gwt.user.client.ui'>
    <g:HTMLPanel>Hello World!</g:HTMLPanel>
</ui:UiBinder>
```
* Next setup the View which contains the widget and uses the UiBinder. [HomePageView.java](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-basic/src/main/java/com/arcbees/myproject/client/application/home/HomePageView.java)
```
// HomePageView.java
package com.arcbees.myproject.client.application.home;
import com.arcbees.core.client.mvp.ViewImpl;
import com.google.gwt.uibinder.client.UiBinder;
import com.google.gwt.user.client.ui.Widget;
import com.google.inject.Inject;

public class HomePageView extends ViewImpl implements HomePagePresenter.MyView {
    public interface Binder extends UiBinder<Widget, HomePageView> {
    }

    @Inject
    public HomePageView(final Binder uiBinder) {
        initWidget(uiBinder.createAndBindUi(this));
    }
}
```

###Creating the Presenter
Create the presenter in which its purpose is to display the view. 

* Create a basic presenter like this: [HomePagePresenter.java](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-basic/src/main/java/com/arcbees/myproject/client/application/home/HomePagePresenter.java):
```
// HomePagePresenter.java
package com.arcbees.myproject.client.application.home;
import com.arcbees.myproject.client.application.ApplicationPresenter;
import com.arcbees.myproject.client.place.NameTokens;
import com.google.inject.Inject;
import com.google.web.bindery.event.shared.EventBus;
import com.gwtplatform.mvp.client.Presenter;
import com.gwtplatform.mvp.client.View;
import com.gwtplatform.mvp.client.annotations.NameToken;
import com.gwtplatform.mvp.client.annotations.ProxyStandard;
import com.gwtplatform.mvp.client.proxy.ProxyPlace;

public class HomePagePresenter extends Presenter<HomePagePresenter.MyView, HomePagePresenter.MyProxy> {
    public interface MyView extends View {
    }

    @ProxyStandard
    @NameToken(NameTokens.home)
    public interface MyProxy extends ProxyPlace<HomePagePresenter> {
    }

    @Inject
    public HomePagePresenter(final EventBus eventBus, final MyView view, final MyProxy proxy) {
        super(eventBus, view, proxy, ApplicationPresenter.TYPE_SetMainContent);
    }
}
```