Hi everyone,

I come with a question about "Require claim" clause.

We use an Apache server as a reverse proxy:
https://prox.domain.com/app1 -> https://app1.domain.internal
https://prox.domain.com/app2 -> https://app2.domain.internal
...

We use the OIDC Apache module to authenticate the user and check if he is allowed to access app1 or app2.

In the claim we receive from authentication server, we have an attribute which is put in an Apache env variable named : OIDC_CLAIM_member_of which looks like "CN=app1,CN=app2".
We also have an Apache env variable corresponding to the application requested:
SetEnvIf Request_Uri "/([a-zA-Z0-9-]*)+/" APP_NAME=$1

In the <Location /> block, we want to use
<Location />
    AuthType openid-connect
    <RequireAll>
        Require valid-user
        Require claim "%{env:OIDC_CLAIM_member_of}~%{env:APP_NAME}"
    </RequireAll>
</Location>

But it seems that the env varaibles are not resolved with their value. And so the Require claim is always false.

Since the version 2.4.2 is now available, do you think it is the good approach?

Thank you very much for your help.

Chrlryo