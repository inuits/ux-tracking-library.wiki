## Create config array
Define your config in the main html file for SPA's (mostly index.html in the root) or in every html file when
when using a static web page.
```javascript
<script lang="javascript">
      uxTrackingConfig = {
        appName: 'appnamehere',
        appKey: 'appkeyhere',                                            
        backendUrl: 'backendurlhere',
        cacheSize: 10,
        sessionType: '{{ SessionType }}',
        sessionId: '{{ sessionId }}'
      };
</script>

//include the library here
```
For more config examples, check [here](https://github.com/inuits/ux-tracking-library/wiki/config)

## Reference the library
```javascript
<script lang="javascript" src="https://bundle.inuits-ux-tracker.tk/bundle.js"></script>
```

