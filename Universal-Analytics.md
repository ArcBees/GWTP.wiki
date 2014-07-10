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
analytics.create();
```

You can chain options after create() for example if you want analytics to work from your dev box try:

```
analytics.create().cookieDomain('none');
```

# Using Universal Analytics

```
analytics.sendPageView(); //sends a pageview
analytics.sendPageView().documentPath("/foo"); //send a pageview with path /foo
```
 

If you need to know when the hit is complete you can add a hit callback.
You might want to do this if you need to track something before loading a new page.

```
analytics.sendPageView().addHitCallback(new HitCallback() {
   @Override
   void onCallback() {
      //Do something after tracking is done.
   }
});
```

## Setting global Options

To set options for all following analytics calls use:

```
analytics.setGlobalSettings()...;
```

eg if you want ips to be anonymized

```
analytics.setGlobalSettings().general().anonymizeIp(true);
```
