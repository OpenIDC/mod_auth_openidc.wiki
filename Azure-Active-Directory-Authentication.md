## Create an App in Entra ID:

1. Go to App registrations, New registration an application
![image](https://github.com/OpenIDC/mod_auth_openidc/assets/8320802/c1c9cef7-1e05-433c-95de-04f850af84ab)
1. Give your app a name. Leave the redirect URI for now and Register.
1. Go to Certificates & secrets, create a new secret and note the Secret Value as you'll need this later.
1. Go to Token Configuration, click on ID, select email and upn, click Add. Accept the permission prompt.
![image](https://github.com/OpenIDC/mod_auth_openidc/assets/8320802/0e29ff00-c817-410e-bdad-1d745563ea9d)
1. If desired click Add groups claim, and add Security groups; select the group token types for ID, Access and SAML (here we use sAMAccountName as they are AD-synced groups).
1. Go to API permissions and click on Grant admin consent and accept it.
1. Go to Authentication, add platform and select Web.
1. Enter a unqiue URL to your Apache server to be used only for the authentication redirect. For example, I am protecting the root of my site, so I will use https://{hostname}/auth/. The URL MUST NOT contain content! This is a 'vanity URL' pubished by the OpenIDC plugin and just used as an endpoint for the auth.
1. Select Access token and ID tokens.
Save everything.

Go to the Overview, and copy the Applicatino (client) ID and note it. Next, click on Endpoints (at the top). Copy the OpenID Connect metadata document endpoint and note this too. 

## Apache

Add the following to the vhost you wish to protect:

        OIDCProviderMetadataURL <Insert the OpenID Connect metadata document endpoint>
        OIDCClientID <Insert the Application (Client) ID>
        OIDCClientSecret <Insert the client secret created earlier>

        # OIDCRedirectURI is a vanity URL that must point to a path protected by this module but must NOT point to any content
        # This can be adjusted to anything, but make sure the app in Entra matches! It can be absolute or relative (as here)
        OIDCRedirectURI /auth/

        # Change this to something else
        OIDCCryptoPassphrase <password>

        # This is the endpoint for auth, so make sure this matches the OIDCRedirectURI above.
        <Location /auth/>
           AuthType openid-connect
           Require valid-user
        </Location>

        # You can protect any other location by adding these as needed.
        <Location />
           AuthType openid-connect
           Require valid-user
        </Location>

### Group authorisation

If you added groups to the claim, you can use these to control access by modifying a Location section to suit:

        <Location />
           AuthType openid-connect
           Require claim groups:mygroup
        </Location>

The group name is the sAmAccountName. Of course this can be adjusted in the claim as needed.
