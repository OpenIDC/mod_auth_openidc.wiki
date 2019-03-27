Hey so im curious about this error message: [Fri Mar 15 19:13:31.349960 2019] [auth_openidc:error] [pid 61605:tid 140036420880128] [client xxx.xxx.xxx.xxx:33670] oidc_util_json_string_print: oidc_util_check_json_error: response contained an "error_description" entry with value: ""state is not set in the request"", referer: https://xxxxx

<!--

NOTE:
A new issue should be about a bug verified with a minimized example or about a new feature request.
New "bug" or "feature" reports not satisfying these requirement will be closed as "invalid".

Questions should go to the mailinglist at:  
mod_auth_openidc@googlegroups.com
The corresponding forum/archive is at:  
https://groups.google.com/forum/#!forum/mod_auth_openidc

-->

###### Environment

- mod_auth_openidc version 2.3.11
- Apache/2.4.37
- Centos 6

###### Expected behaviour
The state parameter being sent
###### Actual behaviour
The state parameter not being sent

###### Configuration and Apache server log files
        OIDCSSLValidateServer Off
        OIDCProviderMetadataURL https://Authdomain/.well-known/member-openid-configuration
        OIDCClientID <clientid>
        OIDCClientSecret <secret>
        OIDCScope openid
        OIDCCryptoPassphrase cryptoPass
        OIDCUserInfoSignedResponseAlg RS256
        OIDCRemoteUserClaim username
        OIDCUserInfoRefreshInterval 0
        OIDCTokenBindingPolicy disabled
        OIDCSessionInactivityTimeout 30
        OIDCSessionMaxDuration 0
        OIDCRedirectURI https://endpoint/vanity.php
        OIDCRemoteUserClaim sub
[Fri Mar 15 19:13:31.349960 2019] [auth_openidc:error] [pid 61605:tid 140036420880128] [client xxx.xxx.xxx.xxx:33670] oidc_util_json_string_print: oidc_util_check_json_error: response contained an "error_description" entry with value: ""state is not set in the request"", referer: https://xxxxx