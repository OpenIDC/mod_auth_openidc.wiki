Since version 2.3.0 the directive `OIDCUnAutzAction` enables step-up authentication scenarios when combined with the following:
- add `OIDCPathAuthRequestParams` that is configurable on a per-path basis and use `OIDCAuthRequestParams` for the static per-provider value
- add `OIDCPathScope` that is configurable on a per-path basis and concatenate with `OIDCScope` as static per-provider value

Sample configuration using `acr_values` and the `acr` claim:
```apache
<Location /user>
  AuthType openid-connect
  Require claim acr:1factor
  Require claim acr:2factor
</Location>

<Location /admin>
  AuthType openid-connect
  Require claim acr:2factor
  OIDCUnAutzAction auth
  OIDCPathAuthRequestParams acr_values=2factor
</Location>
```

Sample using `scope`:

```apache
<Location /user>
  AuthType openid-connect
  Require claim scope:1factor
  Require claim scope:2factor
</Location>

<Location /admin>
  AuthType openid-connect
  Require claim scope:2factor
  OIDCUnAutzAction auth
  OIDCPathScope 2factor
</Location>
```
_**Do not add `Require valid-user` to these `Location`s.** Apache merges multiple `Require` directives in a single container with `RequireAny` (logical OR) unless you wrap them in `<RequireAll>`, and `valid-user` is satisfied by any authenticated user. Adding it therefore short-circuits the `Require claim` checks and step-up authentication will never be triggered._

### Limitations

_**Be aware that using `OIDCUnAutzAction auth` will only work when combined with a single Require statement or `RequireAll`, so using `RequireAny`, multiple `Require claim` statements or `Require not claim` is not supported (since the first failing condition will start re-authentication)! You may be able to get around this by using a single JQ-based complex expression as documented in https://github.com/OpenIDC/mod_auth_openidc/wiki/Authorization#complex-expressions.**_

_**Sometimes it may also be possible to use regular expressions to achieve OR semantics with a single Require statement e.g:**_
```
Require claim acr~L[234]
OIDCUnAutzAction auth
OIDCPathAuthRequestParams acr_values=L2
```

Notes:
  - this setup can lead to infinite redirect loops when the requested scope/acr_value is not granted
  - OpenID Connect Session Management does not work with per-path authn request params & scopes
  - using SSI `.shtml` pages in `ErrorDocument` settings on Locations that use step up authentication may lead to inconsistencies in the step up HTML responses produced by Apache (i.e. containing "excessive HTML" in the form of 2 HTML bodies and a misaligned `Content-Length` header)
