# Using mod_auth_openidc with Keycloak

[Keycloak](https://www.keycloak.org/) and `mod_auth_openidc` are a great fit for self hosted authentication with user administration. The official docs contain a [guide](https://www.keycloak.org/securing-apps/mod-auth-openidc).

*One can use mod_auth_openidc as an OpenID Connect Relying Party with Keycloak, which is described hereafter, or one can use it as an OAuth 2.0 Resource Server, whose setup is described at https://github.com/OpenIDC/mod_auth_openidc/wiki/OAuth-2.0-Resource-Server#keycloak.*

There's a sample setup for local OpenID Connect testing using Docker at https://github.com/Reposoft/openidc-keycloak-test.

You create an `openid-connect` type "client" in your Keycloak realm and enable `Client authentication` (in Keycloak versions before 19 this was called setting the access type to "Confidential"), get a secret from the `Credentials` tab, and put that secret in a conf with something like:
```
	OIDCProviderMetadataURL https://keycloak.example.net/realms/Testrealm/.well-known/openid-configuration
	OIDCRedirectURI https://myserver.example.not/oauth2callback
	OIDCCryptoPassphrase 0123456789
	OIDCClientID testclient
	OIDCClientSecret ca446a2d-a65f-4e84-95a7-d20eb36989d8

	OIDCRemoteUserClaim email
	OIDCScope "openid email"
```

*Note: the `/auth` path prefix was dropped in Keycloak 17; on older versions use `https://<host>/auth/realms/<realm>/.well-known/openid-configuration` instead.*

Without an `OIDCRemoteUserClaim` you'd get usernames like `[user-uuid]@[keycloak-realm-url]` which is unuseful. E-mail works well with Keycloak: `user@example.net` can authenticate as both `user` and the full address.

Single Sign On (SSO) works. Just duplicate your config in multiple `VirtualHost`s or httpd instances and modify the `OIDCRedirectURI` accordingly. You can add multiple "Valid Redirect URIs" in the Keycloak admin ui.


# Roles

To leverage `realm_access` or other roles defined in Keycloak, make sure that Keycloak returns those claims from the user info endpoint rather than associating them with the access token (or even putting them in the ID token). To make sure that role information is accurate and up-to-date you can use `OIDCUserInfoRefreshInterval`.

To add these claims to the user info endpoint, edit the mappings in the Client Scopes settings of the realm, or in the mappers settings of individual clients in the realm. An example mapping for the realm access roles is:
* name: roles
* mapper type: user realm role
* multivalued: on
* token claim name: roles (note that multipart names like "realm_access.roles" don't seem to work)
* claim JSON type: string
* add to userinfo: enabled

This results in userinfo returning:

```
{
  "email": "joe@github.com",
  "email_verified": false,
  "family_name": "Blogs",
  "given_name": "Joe",
  "name": "Joe Blogs",
  "preferred_username": "joe",
  "roles": [
    "realm_role_1",
    "realm_role_2",
    "offline_access",
    "uma_authorization"
  ],
  "sub": "e87ee895-e345-431e-8c94-2197655fc9d5"
}
```