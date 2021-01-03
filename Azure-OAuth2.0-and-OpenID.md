# Authentication

## Create new Application

Login to https://aad.portal.azure.com (or https://portal.azure.com)

App registrations

+ New application registration

* Choose any name that fits for your
* Choose the account type for your environment
* Reply URI
  * Web
  * The URI must be the OIDCRedirectUri you configure in mod_auth_openidc

Hit button "Register"

### Overview

* **Application ID** will be used as `OIDCClientID` in module configuration
* **Directory (tenant) ID** will be needed for your module configuration 

### Manage > Certificates & secrets

+ New Client Secret

* Enter a description
* Choose a expiration duration

Hit button "Add"

*** Copy that value (key) *** You will never see it again !!!
This will be used as `OIDCClientSecret` in module configuration later

### Manage > Token configuration

+ Add optional claim

* Token Type: ID
* Select `upn`

Click button "Add"

* Confirm `Turn on the Microsoft Graph profile permission (required for claims to appear in token).`

Click button "Add"

## Translate names to GUIDs

In a browser visit: `https://login.microsoftonline.com/<enter your domain name here>/v2.0/.well-known/openid-configuration`

The page will show how that domain name is translated to a GUID.

`OIDCProviderMetadataURL https://login.microsoftonline.com/<GUID>/v2.0/.well-known/openid-configuration`

`OIDCProviderJwksUri https://login.microsoftonline.com/<GUID>/discovery/v2.0/keys`

# Authorization

## Customizing claims

You may be able to customize claims returned by Azure https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-claims-mapping to add additional information.

### Example: Adding groups to claims

1. Open app registration created earlier
2. Go to Manager > Token configuration
3. + Add groups claims
4. Select the groups you want to add and select format (Group Id, sAMAccoutName, ...).
5. Click on "Add" button
