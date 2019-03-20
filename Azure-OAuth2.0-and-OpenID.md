# Authentication

## Create new Application

Login to https://aad.portal.azure.com

App registrations

+ New application registration

Type: Web app / API
Sign-on URL: ( This will be the first reply to url Azure will use to redirect back to your app )

Hit button "Create"

Application ID will be used as `OIDCClientID`


## Settings

### Keys

Save

*** Copy that key *** You will never see it again !!!

This will be used as `OIDCClientSecret`

### Reply Url

Add any other valid reply url

## Translate names to GUIDs

In a browser visit: `https://login.microsoftonline.com/<enter your domain name here>/v2.0/.well-known/openid-configuration`

The page will show how that domain name is translated to a GUID.

`OIDCProviderMetadataURL https://login.microsoftonline.com/<GUID>/v2.0/.well-known/openid-configuration`

`OIDCProviderJwksUri https://login.microsoftonline.com/<GUID>/discovery/v2.0/keys`

# Authorization

## Customizing claims

You may be able to customize claims returned by Azure https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-claims-mapping


