# Universal Analytics

### Upgrading from Google Analytics

The UniversalAnalytics Interface is a superset of GoogleAnalytics so your existing code should continue to work if you install the UniversalAnalyticsModule.

If you don't want to use Universal Analytics you can continue to use GoogleAnalytics only with: 

`
install(new GoogleAnalyticsModule.Builder("UA-XXXXXX-X").build());
`

## Installing Universal Analytics

```
install(new UniversalAnalyticsModule.Builder("UA-XXXXXX-X").build());
```

This will setup universal analytics automatically with a page tracker.

If you want to manually setup Universal Analytics use:

```
install(new UniversalAnalyticsModule.Builder("UA-XXXXXX-X").autoCreate(false).build());
```

Then in your bootstrapper call:

```
analytics.create().go()
```

You can add options between create() and go() for example if you want analytics to work from your dev box try:

```
analytics.create().cookieDomain('none').go()
```

# Using Universal Analytics

Universal Analytics uses a variation on the builder pattern
The basic call pattern is command(), option()..., go();

eg:

```
analytics.sendPageView().go(); //sends a pageview
analytics.sendPageView().documentPath("/foo").go(); //send a pageview with path /foo
```
 

If you need to know when the hit is complete you can use a hit callback in the go command.
You might want to do this if you need to track something before loading a new page.

```
analytics.sendPageView().go(new HitCallback() {
   @Override
   void onCallback() {
      //Do something after tracking is done.
   }
});
```

## Setting global Options

To set options for all following analytics calls use:

```
analytics.setGlobalSettings()...go();
```

eg if you want ips to be anonymized

```
analytics.setGlobalSettings().general().anonymizeIp(true).go();
```
