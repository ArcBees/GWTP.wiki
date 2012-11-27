# Introduction

GWTP gives you the choice between a compound jar, `gwtp-all` and a series of smaller jars containing each of the components. 

If you are not using Maven and don't care about the size of your server-side artifacts, simply use the compound jar. It will not make your client-side javascript code bigger since GWT compiles only what it needs.

However, if you want to minimize the size of your server-side classes (for example to reduce cold start-up time on AppEngine), then you will probably want to use only the jars you need. This page describes the jars needed for every component listed in [[Overview of the library]]:

**MVP component**<br/>
  * `gwtp-mvp-client`
  * `gwtp-clients-common`<br/>
**Dispatch component**<br/>
  * `gwtp-dispatch-client`
  * `gwtp-clients-common`
  * `gwtp-dispatch-shared` (server-side)
  * `gwtp-dispatch-server` (server-side)
  * `gwtp-dispatch-server-guice` (server-side, for Guice, GWTP 0.6+)
  * `gwtp-dispatch-server-spring` (server-side, for Spring, GWTP 0.6+)<br/>
**Crawler component**<br/>
  * `gwtp-crawler` (server-side)
  * `gwtp-crawler-service` (server-side, on the crawler service app)
  * TODO (See [http://code.google.com/p/gwt-platform/issues/detail?id=298 Issue 298])<br/>
**Annotation component**<br/>
  * `gwtp-processors`

The jars noted as _server-side_ need to be deployed on your server, the others are only needed for compilation or testing.