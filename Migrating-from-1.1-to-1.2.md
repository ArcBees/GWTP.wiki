There is very little breaking changes between 1.1 and 1.2, but some classes got moved from one package to another.

## Moved classes
You will want to go through all your files and update your imports for the following classes. Using modern IDE, a simple search and replace across all files may be enough to save you the hassle.

`com.gwtplatform.mvp.client.proxy.PlaceRequest` -&gt; `com.gwtplatform.mvp.shared.proxy.PlaceRequest`
`com.gwtplatform.mvp.client.proxy.TokenFormatter` -&gt; `com.gwtplatform.mvp.shared.proxy.TokenFormatter`
`com.gwtplatform.mvp.client.proxy.ParameterTokenFormatter ` -&gt; `com.gwtplatform.mvp.shared.proxy.ParameterTokenFormatter `
`com.gwtplatform.mvp.client.proxy.RouteTokenFormatter ` -&gt; `com.gwtplatform.mvp.shared.proxy.RouteTokenFormatter `