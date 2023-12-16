Since version 2.4.15rc9 mod_auth_openidc allows for collection and retrieval of a number of metrics that are designed to be used in systems monitoring and alerting tools such as [Prometheus](https://prometheus.io/docs/introduction/overview/).

### Measurements
The [`OIDCMetricsData`](https://github.com/OpenIDC/mod_auth_openidc/blob/master/auth_openidc.conf#L1014-L1022) primitive configures the top level classes of metrics that will be collected. Supported metric classes are:

- `authtype`  
  the authentication handler type split out per `AuthType`: `openid-connect`, `oauth20` and `auth-openidc`
- `authn`  
  authentication request generation and response processing
- `authz`  
  authorization errors per `OIDCUnAuthzAction` (per Require statement, not overall)
- `require.claim`  
  matches/errors count of `Require claim` directives (per Require statement, not overall)
- `requests`  
  requests to the provider endpoints (metadata retrieval, token request, refresh requests and userinfo requests)
- `session`  
  existing session handling
- `cache`  
  cache read/write/errors
- `redirect_uri`  
  requests to the Redirect URI
- `content`  
  requests to the content handler, split out per types of request (`info`, `metrics`, `jwks`, etc.)

[*The detailed list of all metrics with their description will be included here when ready for final release in 2.4.15*]

### Types

Two types of metrics exists, counters, recorded a simple number and timings, recorded as a histogram.

### Process

The measurements are recorded per virtual host in a local in-memory hash table for performance reasons. The local data is flushed to shared memory in a dedicated thread that runs every 5 seconds per virtual host. Notice that any data consumed on `OIDCMetricsPublish` is therefore max 5 seconds behind. The shared memory is shared between all of the virtual hosts configured on the same Apache instance. Retrieval of the data on `OIDCMetricsPublish` returns and resets the counters/timings for all virtual hosts.

### Retrieval
The [`OIDCMetricsPublish`](https://github.com/OpenIDC/mod_auth_openidc/blob/master/auth_openidc.conf#L1024-L1029) primitive configures where the data is published. This URL may contain sensitive data and can be protected by any available Apache mechanism (including e.g. `AuthType oauth20)`. This can be done as part of the virtual host that runs mod_auth_openidc but one may also define a separate virtual host in the same Apache server to publish the data, e.g.:
```apache
<VirtualHost _default_:8443>
  SSLEngine on	
  OIDCMetricsPublish  /_mod_auth_openidc/metrics
  Require ip 192.168
</VirtualHost>
```
Data can be retrieved configured in Prometheus format (the default) or (internal) JSON format e.g. `https://localhost/_mod_auth_openidc/metrics?format=json`

### Advanced
Use `RequireAny` with `Require claim <sub>` for user specific access count.
