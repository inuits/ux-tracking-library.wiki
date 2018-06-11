#### uxTrackingConfig

| key | type | example |
| --- | --- | --- |
| **appName** | string |'appnamehere' |
| **appKey** | string | 'appkeyhere' |                                           
| **backendUrl** | string | 'https://backendurl.here/' |
| cacheSize | number | 10 |
| sessionType | localstorage/cookies | 'localstorage' |
| sessionId | string | 'sessionIdHere' |


#### CacheSize (Default 10)

The amount of actions you want to cache in localstorage before sending all the cached actions.

#### SessionType
To provide a way to organize the logs per session (which user was providing the actions) we give several options:  

* LocalStorage
* Cookies
* More to come..

The two available options are implemented by setting the `{{ sessionType }}` to `localstorage` or `cookies`.

The default is `cookies`.


#### SessionId
This is the id you used for keeping track of the currently logged in user (in a manner defined by the SessionType above).
This could be `cookies.set('sessionId', myUsername);` or `localStorage.setItem('sessionId', myUsername);` or anything else
available by the SessionType.
