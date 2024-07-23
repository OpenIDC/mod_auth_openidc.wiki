# Using mod_auth_openidc with LemonLDAP::NG

[LemonLDAP::NG](https://www.lemonldap-ng.org) is a free SSO and Access Management software working as OpenID Connect Provider with mod_auth_openidc.

## LemonLDAP::NG OIDC service

LemonLDAP::NG must be configured as OIDC provider. This can be done with [these commands](https://lemonldap-ng.org/documentation/latest/cli_examples#configure_openid_connect_identity_provider).

You should then be able to see the OIDC metadata on http://auth.example.com/.well-known/openid-configuration

## Set mod_auth_openidc configuration

The configuration of mod_auth_openidc is standard, for example:
```
    OIDCProviderMetadataURL http://auth.example.com/.well-known/openid-configuration
    OIDCClientID openidc
    OIDCClientSecret secret
    OIDCRedirectURI http://openidc.example.com/redirect_uri
    OIDCCryptoPassphrase test
```

## Register mod_auth_openidc in LemonLDAP::NG

You need to register mod_auth_openidc as OIDC RP in LemonLDAP::NG, this can be done with [these commands](https://lemonldap-ng.org/documentation/latest/cli_examples#register_an_openid_connect_relying_party).

For example:
```
# /usr/share/lemonldap-ng/bin/lemonldap-ng-cli -yes 1 addKey \
    oidcRPMetaDataExportedVars/testrp email mail \
    oidcRPMetaDataExportedVars/testrp family_name sn \
    oidcRPMetaDataExportedVars/testrp name cn
# /usr/share/lemonldap-ng/bin/lemonldap-ng-cli -yes 1 addKey \
    oidcRPMetaDataOptions/testrp oidcRPMetaDataOptionsClientID openidc \
    oidcRPMetaDataOptions/testrp oidcRPMetaDataOptionsClientSecret secret
# /usr/share/lemonldap-ng/bin/lemonldap-ng-cli -yes 1 addKey \
    oidcRPMetaDataOptions/testrp oidcRPMetaDataOptionsRedirectUris 'http://openidc.example.com/redirect_uri' \
    oidcRPMetaDataOptions/testrp oidcRPMetaDataOptionsPostLogoutRedirectUris 'http://openidc.example.com/'
# /usr/share/lemonldap-ng/bin/lemonldap-ng-cli -yes 1 addKey \
    oidcRPMetaDataOptions/testrp oidcRPMetaDataOptionsIDTokenSignAlg RS512 \
    oidcRPMetaDataOptions/testrp oidcRPMetaDataOptionsIDTokenExpiration 3600 \
    oidcRPMetaDataOptions/testrp oidcRPMetaDataOptionsAccessTokenExpiration 3600
```
