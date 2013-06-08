Moving from .7 to 1.0 and the changes that have occurred. 

Before you try to migrate the project, be sure to sample an archetype with the latest and greatest additions to GWTP. This guide should help give you a feel for how things fit together. Most of the changes regard how the defaults are setup so its easier to get off the ground quicker and won't affect preexisting application designs.

## Notable Changes
There are a few breaking changes and some changes that are built by the generator to make life easier. Listed are a the changes that will affect migration to 1.0. 

1. Default GWTP Bootstrapping
 - new project module inherits
 - removed project entrypoint
 - removed ginjector interface
 - added default placemanager
 - dispatch module configuration change
2. Changed Widget to IsWidget in Slots
3. Removed uber-jar gwtp-all
4. PlaceRequest upgraded to use builder

##Migration Changes
More defaults to GWTP have been added and those changes have occurred to eliminate boiler plate and help get projects up in going quickly.  

Switching from GWTP 0.7 to 1.0 doesn't need any special modifications other than incrementing the dependency and modifying the slot method signatures Widget to IsWidget. To take advantage of some of the new default features checkout [[Bootstrapping]] for more information. GWTP is quite flexible and provides many defaults to get up and going quickly and all of them can be overridden. 

When upgrading your project, branch or back it up before you start. It's possible to get lost in errors if you don't step through the process methodically. 

###Dependencies
Start by updating the GWTP dependency to 1.0. Be sure to update GWT, gin and guice if needed. Don't forget to check for other possibile dependency updates. Find out more on how to setup maven here [[Maven-Configuration]].

###Entrypoint
The entry point can be changed to a default GWTP entry point. See [[Bootstrapping]] for entry point options. Update the Client module if you update the entry point. 

###ClientModule
The client module can be updated depending on the configuration. See [[Bootstrapping]] for more information. Here is a good [example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-basic/src/main/java/com/arcbees/project/client/gin/ClientModule.java).

###PlaceManager
A simple place manager has been added by default, and can easily modified. Refer to the [[PlaceManager]] guide for more information. 

###IsWidget
This is a breaking change and has to be updated in GWTP 1.0. The views slot method signatures have changed for to use IsWidget in the signature. This change will not affect any pre-existing designs, widgets or composites that are widgets or in other words only the signature has to change. And it will give you the option to build your widgets as an IsWidget. Check out this [example](https://github.com/ArcBees/ArcBees-tools/blob/master/archetypes/gwtp-appengine-objectify/src/main/java/com/arcbees/project/client/application/ApplicationView.java#L43) here.

##Hired Migration
Another option is hire a specialist from ArcBees to migrate your project with ease. Contact and get a bid from [ArcBees.com](http://arcbees.com) and find out what your options are.

###Community Help
Ask for help in the [GWTP Community](https://plus.google.com/communities/113139554133824081251) if you get stuck. 