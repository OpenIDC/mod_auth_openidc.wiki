```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Apache / mod_auth_openidc
    participant P as OpenID Connect Provider
    participant App as Protected Application

    B->>A: 1. request protected resource (no session cookie)
    A-->>B: authentication request redirect + state cookie
    B->>P: authenticate
    P-->>B: 2. authentication response to OIDCRedirectURI
    B->>A: authentication response + state cookie
    A->>P: token request (code)
    P-->>A: id_token, access_token, [refresh_token]
    A->>P: userinfo request (optional)
    P-->>A: claims
    Note over A: 3. filter claims (black/whitelist, OIDCFilterClaimsExpr)
    Note over A: 4. create session, store claims + timers
    A-->>B: redirect to original URL + session cookie, delete state cookie
    B->>A: 5. request protected resource + session cookie
    Note over A: authorize via Require directives (OIDCUnAutzAction)
    A->>App: 6. propagate claims as headers / environment variables
    App-->>B: response
```

### 1. Unauthenticated Request
An unauthenticated user is redirected to the Provider with an authentication request tracked by a state cookie, unless other behaviour is configured with `OIDCUnAuthAction`.

### 2. Authentication and Response
After authentication at the Provider, the user is redirected back to the `OIDCRedirectURI` where - after validating the state cookie - mod_auth_openidc exchanges the authorization code for an `id_token`, an `access_token` and possibly a `refresh_token`.

### 3. Claims Filtering
The claims returned by the Provider in the `id_token` and the `userinfo` endpoint are filtered according to the blacklist/whitelist filter and subsequently -if configured - processed by the `OIDCFilterClaimsExpr`, the resulting set of claims is stored in the session.

### 4. Session Creation
A session is created for the authenticated user that is stored in the cache and tracked by a session cookie. Stored with the session are the claims, a max lifetime timer, inactivity timer, etc.  The user is then redirected back to the original URL that they wanted to access whilst setting a session cookie and deleting the state cookie.

### 5. Authenticated Request
Upon application access with a session cookie,  mod_auth_openidc will authorize the user according to the `Require` directives and the behaviour configured by `OIDCUnAutzAction`. This may lead to a 401 Unauthorized or another redirect (back to 1.) in case of stepup authentication.

### 6. Claims Propagation
When the authentication and authorization has checked out, the module will pass claims to the application in the form of environment variables and/or - in case of proxying to a backend - HTTP headers. This behaviour is configured with `OIDCPassClaimsAs` and `OIDCPassIDTokenAs`. Filtering and processing for the claims from the userinfo endpoint (and not filtered out earlier) can be applied before propagating them  with `OIDCUserInfoClaimsExpr` after which `OIDCPassUserInfoAs` is applied to send the claims in specific formats.
