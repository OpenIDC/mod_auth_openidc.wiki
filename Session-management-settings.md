These settings are only relevant in an OpenID Connect Relying Party setup.

## OIDCSessionInactivityTimeout \<seconds\>
Interval in seconds after which the session will be invalidated when no interaction has occurred. When not defined, the default is 300 seconds.

## OIDCSessionMaxDuration \<seconds\>
Maximum duration of the application session
When not defined the default is 8 hours (3600 * 8 seconds).
When set to 0, the session duration will be set equal to the expiry time of the ID token.
NB: this can be overridden on a per-OP basis in the .conf file using the key: session_max_duration

## OIDCSessionType server-cache[:persistent]|client-cookie[:persistent]
OpenID Connect session storage type.
* "server-cache" server-side caching storage.
* "client-cookie" uses browser-side sessions stored in a cookie; see also OIDCSessionCookieChunkSize next

A suffix ":persistent" can be added if you want to use a persistent cookie that survives browser restarts
instead of a session cookie that is tied to the lifetime of the browser session.
The "expires" value of the persistent cookie is controlled by the OIDCSessionInactivityTimeout setting.
When not defined the default "server-cache" is used.

## OIDCSessionCacheFallbackToCookie [On|Off]

Fallback to "OIDCSessionType client-cookie" when "OIDCSessionType server-cache" is set and the primary cache mechanism (e.g. memcache or redis) fails. Note that this will come at a cost of:
1. performance
   1) since on each subsequent request the primary cache will still be polled and failback will happen as soon as the primary cache is available again
   2) information other than sessions cannot be cached, e.g. resolved access tokens or metadata; see: OIDCCacheType
2. security, since nonce's and jti's are not cached, see: OIDCCacheType
3. (prototype) functionality, since request_uri's won't work anymore

When not defined the default is "Off".

## See also
You can find all configuration parameters here:
https://github.com/zmartzone/mod_auth_openidc/blob/master/auth_openidc.conf