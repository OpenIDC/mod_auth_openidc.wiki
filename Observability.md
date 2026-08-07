Since version 2.4.15.1 mod_auth_openidc allows for collection and retrieval of a number of metrics that are designed to be used in systems monitoring and alerting tools such as [Prometheus](https://prometheus.io/docs/introduction/overview/).

### Metrics
The [`OIDCMetricsData`](https://github.com/OpenIDC/mod_auth_openidc/blob/master/auth_openidc.conf) primitive configures the top level classes of metrics that will be collected.

Entries below that carry an `(added in <version>)` note were introduced after metrics were first released; everything else has been available from the start.

#### Classes
```
authtype        Request counter, overall and per AuthType: openid-connect, oauth20 and auth-openidc.
authn           Authentication request creation and response processing.
authz           Authorization errors per OIDCUnAutzAction (per Require statement, not overall).
require.claim   Match/failure count of Require claim directives (per Require statement, not overall).
claim           Claims per value (added in 2.4.16.8).
provider        Requests to the provider [token, userinfo, metadata] endpoints.
session         Existing session processing.
cache           Cache read/write timings and errors.
logout          Front- and back-channel logout processing (added in 2.4.21).
redirect_uri    Requests to the Redirect URI, per type.
content         Requests to the content handler, per type of request: info, metrics, jwks, etc.
```

Metrics are recorded and published per defined virtual host in Apache. Two types of metrics exists:
- timers: recorded as a histogram: count, sum and 11 buckets (0.1, 0.5, 1, 5, 10, 50, 100, 500, 1000 and 5000 ms, plus `+Inf`)
- counters: recorded as a cumulative total

#### Timers
```
authtype.handler     Histogram of the overall authn+authz processing time.
authn.request        Histogram of authentication requests.
authn.response       Histogram of authentication responses.
session.valid        Histogram of successfully validated existing sessions.
provider.metadata    Histogram of provider discovery document requests.
provider.token       Histogram of provider token requests.
provider.refresh     Histogram of provider refresh token requests.
provider.userinfo    Histogram of provider userinfo requests.
provider.jwks        Histogram of provider JWKs document requests (added in 2.4.21).
provider.par         Histogram of provider pushed authorization requests (added in 2.4.21).
cache.read           Histogram of cache read requests.
cache.write          Histogram of cache write requests.
```
#### Counters
```
authtype.mod_auth_openidc              Nr of requests handled by mod_auth_openidc.
authtype.openid-connect                Nr of requests handled by AuthType openid-connect.
authtype.oauth20                       Nr of requests handled by AuthType oauth20.
authtype.auth-openidc                  Nr of requests handled by AuthType auth-openidc.
authtype.declined                      Nr of requests not handled by mod_auth_openidc.
authn.request.error.url                Nr of errors matching the incoming request URL against the configuration.
authn.response.error.state-mismatch    Nr of state mismatch errors in authentication responses.
authn.response.error.state-expired     Nr of state expired errors in authentication responses.
authn.response.error.provider          Nr of errors returned by the provider in authentication responses.
authn.response.error.protocol          Nr of protocol errors handling authentication responses.
authn.response.error.remote-user       Nr of errors identifying the remote user based on provided claims.
authz.action.auth                      Nr of step-up authentication requests.
authz.action.401                       Nr of 401 authorization errors.
authz.action.403                       Nr of 403 authorization errors.
authz.action.302                       Nr of 302 authorization errors.
authz.error.oauth20                    Nr of AuthType oauth20 (401) authorization errors.
require.claim.match.<claim-value>      Nr of (per-) Require claim authorization matches.
require.claim.error.<claim-value>      Nr of (per-) Require claim authorization errors.
claim.id_token.<claim-name>            Nr of claim values in the ID Token (added in 2.4.16.8).
claim.userinfo.<claim-name>            Nr of claim values returned from the Userinfo Endpoint (added in 2.4.16.8).
provider.metadata.error                Nr of errors retrieving a provider discovery document.
provider.token.error                   Nr of errors making a token request to a provider.
provider.refresh.error                 Nr of errors refreshing the access token at the token endpoint.
provider.userinfo.error                Nr of errors calling a provider userinfo endpoint.
provider.http.connect.error.<string>   Nr of (libcurl) provider/network connectivity errors.
provider.http.response.code.<code>     Nr of HTTP response code calling a provider endpoint.
provider.jwks.error                    Nr of errors retrieving a provider JWKs document (added in 2.4.21).
provider.par.error                     Nr of errors making a pushed authorization request to a provider (added in 2.4.21).
provider.registration.error            Nr of errors registering a client dynamically at a provider (added in 2.4.21).
provider.revocation.error              Nr of errors revoking a token at a provider revocation endpoint (added in 2.4.21).
provider.dpop.retry                    Nr of provider calls retried with a fresh DPoP nonce (added in 2.4.21).
session.error.cookie-domain            Nr of cookie domain validation errors for existing sessions.
session.error.expired                  Nr of sessions that exceeded the maximum duration.
session.error.refresh-access-token     Nr of errors refreshing the access token before expiry in existing sessions.
session.error.refresh-user-info        Nr of errors refreshing claims from the userinfo endpoint in existing sessions.
session.error.general                  Nr of existing sessions that failed validation.
session.fallback-cookie                Nr of sessions stored in a browser cookie after a session cache write failure (added in 2.4.21).
cache.cache.error                      Nr of cache read/write errors.
cache.cache.retry                      Nr of cache operations retried after a backend failure (added in 2.4.21).
logout.backchannel                     Nr of back-channel logout requests processed successfully (added in 2.4.21).
logout.backchannel.error               Nr of back-channel logout requests rejected (added in 2.4.21).
redirect_uri.authn.response.redirect   Nr of authentication responses received in a redirect.
redirect_uri.authn.response.post       Nr of authentication responses received in a HTTP POST.
redirect_uri.authn.response.implicit   Nr of (presumed) implicit authentication responses to the redirect URI.
redirect_uri.discovery.response        Nr of discovery responses to the redirect URI.
redirect_uri.request.logout            Nr of logout requests to the redirect URI.
redirect_uri.request.jwks              Nr of JWKs retrieval requests to the redirect URI.
redirect_uri.request.session           Nr of session management requests to the redirect URI.
redirect_uri.request.refresh           Nr of refresh access token requests to the redirect URI.
redirect_uri.request.request_uri       Nr of Request URI calls to the redirect URI.
redirect_uri.request.remove_at_cache   Nr of access token cache removal requests to the redirect URI.
redirect_uri.request.revoke_session    Nr of revoke session requests to the redirect URI.
redirect_uri.request.info              Nr of info hook requests to the redirect URI.
redirect_uri.request.dpop              Nr of DPoP proof requests to the redirect URI (added in 2.4.16).
redirect_uri.error.provider            Nr of provider authentication response errors received at the redirect URI.
redirect_uri.error.invalid             Nr of invalid requests to the redirect URI.
content.request.declined               Nr of requests declined by the content handler.
content.request.info                   Nr of info hook requests to the content handler.
content.request.dpop                   Nr of DPoP proof requests to the content handler (added in 2.4.16).
content.request.jwks                   Nr of JWKs requests to the content handler.
content.request.discovery              Nr of discovery requests to the content handler.
content.request.post-preserve          Nr of HTTP POST preservation requests to the content handler.
content.request.authn-post             Nr of HTTP POST authentication requests to the content handler (added in 2.4.16.11).
content.request.unknown                Nr of unknown requests to the content handler.
```

### Collection

The measurements are recorded per virtual host in a local in-memory hash table for performance reasons. The local data is flushed to shared memory in a dedicated thread that runs every 5 seconds per virtual host. Notice that any data consumed on `OIDCMetricsPublish` is therefore max 5 seconds behind. The shared memory is shared between all of the virtual hosts configured on the same Apache instance. Retrieval of the data on `OIDCMetricsPublish` returns and resets the counters/timings for all virtual hosts.

### Retrieval
The [`OIDCMetricsPublish`](https://github.com/OpenIDC/mod_auth_openidc/blob/master/auth_openidc.conf) primitive configures where the data is published. This URL may contain sensitive data and can be protected by any available Apache mechanism (including e.g. `AuthType oauth20`). This can be done as part of the virtual host that runs mod_auth_openidc but one may also define a separate virtual host in the same Apache server to publish the data, e.g.:
```apache
<VirtualHost 192.168.0.200:8080>
  OIDCMetricsPublish  /metrics
  Require ip 192.168
</VirtualHost>
```
Data can be retrieved in a number of formats (see below), using the `format` query parameter. The format-specific default setting whether or not counters/timings are reset on retrieval can be overruled using the parameter `reset` with values `true`|`false`.

### Formats

The URL configured in `OIDCMetricsPublish` returns the collected metrics data in a specified format, passed in the `format=<value>` query parameter. The following formats are supported, listed with their reset setting default:
- `format=prometheus&reset=false` (default)  
   the [Prometheus](#prometheus) [text-based exposition](https://prometheus.io/docs/instrumenting/exposition_formats/) format
- `format=json&reset=true`  
  [JSON](#json) a custom extended JSON format with descriptions and labels
- `format=status&reset=false`  
   [Status](#status)  a short text response containing a single `OK` line, meant to be using in monitoring/uptime tools such as Nagios, optionally extended to `OK: <counter-value>` by retrieving a specific counter in the provided `server_name=<vhost>&counter=<metric-name>[&value=<value>][&name=<name>]` parameters.
- `format=internal&reset=false`  
  [Internal](#internal) a terse internal JSON-based representation of the data that is stored in shared memory, without textual labels or descriptions, only used for debugging
