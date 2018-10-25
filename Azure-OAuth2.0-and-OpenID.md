# Azure OAuth2.0/OpenID with mod_auth_openidc

Authenticating against your Azure AD is fairly straight-forward, but requires that you know a few things. Most of your URLs and other things you'll need can be found by hitting a JSON endpoint that's specific to your Azure AD Directory (**tenant**).

`https://login.microsoftonline.com/TENANT_ID/v2.0/.well-known/openid-configuration`

We'll go over how to get the information you need here.

## Gathering Information

1. Your `tenant_id` which you can get from your [Azure Portal AD Settings Page](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/Properties) where it will be referred to as the `Directory ID`
1. Your `app_id`. This you get when you create a new App in the [Azure Portal](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)
1. Your `app_password`. You'll get this when you go through setting up the rest of the newly registered App you just created.
1. The `some_custom_passphrase` should be something you generate that's lengthy and specific to your server. Generally, this is some 32-character long thing, like: `ZasT5bgtwzA4RKcGPz68wvWVtBj8dzwV` or some such.

## Apache Configuration
****
You use the above pieces of information to create your OpenIDC configuration in your Apache config file (generally within a `VirtualHost` directive) like so:

```
#LogLevel auth_openidc:debug
OIDCProviderMetadataURL https://login.microsoftonline.com/TENANT_ID/v2.0/.well-known/openid-configuration
OIDCProviderJwksUri https://login.microsoftonline.com/TENANT_ID/discovery/v2.0/keys
OIDCRedirectURI https://your_apache_server_fqdn/secure/uri
OIDCCookieDomain your_apache_server_fqdn
OIDCClientID app_id
OIDCClientSecret app_password
OIDCCryptoPassphrase some_custom_passphrase
OIDCScope "openid email"
OIDCResponseType id_token
OIDCResponseMode form_post

OIDCSessionMaxDuration 0
OIDCRemoteUserClaim email
OIDCSessionType client-cookie:persistent
```

Then use your config in `Location` or `Directory` directives as follows:

```
DocumentRoot "/var/www/html"
<Directory /var/www/html>
    SSLRequireSSL
    SSLOptions +StdEnvVars

    AuthType openid-connect
    require valid-user

    Options Includes FollowSymLinks
    AllowOverride AuthConfig Limit
    Order allow,deny
    Allow from all
</Directory>

<Location /secure/uri/>
    AuthType openid-connect
    Require valid-user
</Location>
```