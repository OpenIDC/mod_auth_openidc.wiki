As contributed by scott@tropare.com:

So the setup I have is a login server (my OP) and API server (my RP) and a 3rd party developer server who has a shared client_id and secret with my OP.

Basically I want to use mod_auth_openidc to do introspection using Oauth 2.0 and use phpOIDC as my OP.

The 3rd party will redirect to my login server, the end user will log in, redirect back to the 3rd party page, who will then use they access token they received to make a call to my RP, protected by mod_auth_openidc.

The secret sauce here is that phpOIDC does not have a token validate features, at least one that conforms to the spec at:

https://tools.ietf.org/html/draft-ietf-oauth-introspection-05

Then answer is you have to add your own `validatetoken` function to phpOIDC.

Inside your function that you add to `phpOP/index.php`, make sure you call `is_client_authenticated()` in `phpOP/index.php` (mod_auth_openidc will pass the client and secret as part of it's validate token pass).

Make sure you call the above and fail if the client is not authenticated so you conform to the part of the spec that says:

> To prevent unauthorized token scanning attacks, the endpoint MUST
> also require some form of authorization to access this endpoint, such
> as client authentication as described in OAuth 2.0 [RFC6749]


Set your :

    OIDCOAuthIntrospectionEndpointAuth client_secret_basic

in apache conf, and also set the same in the phpOIDC configuration.

The other issue I had was having the correct encryption and signing algorithms defined on both ends, make sure they all match up.

Once you've done all of that, grab the access_token from the http request, then do the following in your PHP code.

            if(is_client_authenticated()) {
                $token = db_find_access_token($access_token);
                if($token) {
                        $db_client = db_get_client($token['client']);
                        if(!$db_client)
                                throw new BearerException('invalid_request', 'Invalid Client ID');
                        $tinfo = json_decode($token['info'], true);
                        $userinfo = Array();

                        $db_user = db_get_user($tinfo['u']);
                        $scopes = explode(' ', $tinfo['g']['scope']);
                        if(in_array('openid', $scopes)) {
                                $userinfo['sub'] = wrap_userid($db_client, $tinfo['u']);
                        }

If everything is all good, then do:

                       $token_response = array(
                                'active' =>  true,
                                'sub' => $userinfo['sub']
                        );

            header("Content-Type: application/json");
            header("Cache-Control: no-store");
            header("Pragma: no-cache");
            echo json_encode($token_response);

If it's not good do:

         $token_response = array (
                                'active' => false
                        );


Once I get my code cleaned up a bit, I'll do a pull request on the phpOIDC tree and get it into the base source.  Hans was very awesome in answering my noob questions, and I wanted to share my solution, and share the love , and possibly help someone else over the same hump.

Also here is my complete Authintrospection apache config

        OIDCOAuthIntrospectionEndpoint https://login.myhost.com/phpOp/index.php/validatetoken
        OIDCOAuthClientSecret <mysecret>
        OIDCOAuthIntrospectionEndpointParams grant_type=authorization_code&client_id=<myclientid>
        OIDCOAuthIntrospectionEndpointMethod GET
        OIDCOAuthIntrospectionTokenParamName access_token
        OIDCOAuthIntrospectionEndpointAuth client_secret_basic

NOTE: My RP mod_auth_openidc server uses a different client_id and secret than the 3rd party that is sending the user to the login page and making the API requests to the RP server.

I added the code to a pull request at:

https://bitbucket.org/PEOFIAMP/phpoidc/pull-request/5/added-function-to-handle-token-validation/diff

This has the complete code to add to phpOIDC to add this support.
