Frequently Asked Questions
==========================

1. How do I configure **mod_auth_openidc**?  
Take a look at the (simple) examples in the `README` first:  
https://github.com/pingidentity/mod_auth_openidc/blob/master/README.md  
For an exhaustive overview of all configuration options, see:  
https://github.com/pingidentity/mod_auth_openidc/blob/master/auth_openidc.conf

2. After authentication with my Provider there's an error when returning to the protected site.  
This is usually a problem with the Cookie settings. Make sure that your `OIDCRedirectURI` is a path that is protected by **mod_auth_openidc**, also make sure that the target URL that you access matches the `<proto>://<host>/<path>` setting of `OIDCRedirectURI` and (when in use) make sure you align the `OIDCCookiePath` and/or `OIDCCookieDomain` settings with both the `OIDCRedirectURI` and the target application URL as well.

3. Why don't I see any HTTP headers being set in my browser?  
The headers are not passed to the browser; they are set server-side only and can only be read by the protected application. This is for (obvious) security reasons and in fact any suspicious headers (e.g. starting with `OIC_CLAIM_` if using the defaults) set by the browser will be scrubbed.

4. Will **mod_auth_openidc** work when combined with Apache Proxy modules (`mod_proxy_*`)?  
Yes, you may have to fiddle (or not) with the module loading order but it will work. In fact this is a primary usecase that allows you to deploy an Apache Proxy in front of the applications you want to protect so you can enable OpenID Connect authentication for your applications without touching the code. The user identity information will be passed to your application in HTTP headers (and, if enabled, the `REMOTE_USER` header).

5. How do I run **mod_auth_openidc** behind a (reverse) proxy?  
**mod_auth_openidc** can be deployed behind a proxy by having that proxy pass in the X-Forwarded-Proto and X-Forwarded-Port headers for making **mod_auth_openidc** aware of the external protocol (http/https) and port that browsers use to access the protected application. The proxy also needs to preserve the Host header that is sent by the browser, e.g. in an Apache Proxy one would use `ProxyPreserveHost` configuration primitive to do that.