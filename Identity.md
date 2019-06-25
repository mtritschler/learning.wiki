# Identity

## OAuth2.0

* [Authorization Grants][oauth20-spec-grants] are credentials representing the resource owner's authorization (to access its protected resources) used by the client to obtain an access token. There are four grant types; authorization code, implicit, resource owner password credentials, and client credentials. See also [here][auth0-which-grant] for information in which cases which grant should be used.

  * The [Authorization Code][oauth20-spec-grants-authcode] is obtained by using an Authorization Server as intermediary between the Resource Owner and a Client. The Client redirects to the Resource Owner to the Authorization Server where he presents his credentials. Once the Resource Owner grants access to the requested resource, the Authorization Server generates an Authorization Code and redirects the Resource Owner back to the client with that code in the URI fragment. The Client can then use this code to access the protected resource.

  * In the [Implicit][oauth20-spec-grants-implicit] grant flow, the Client directly obtains an Access Token from the Authorization Server instead of an Authorization Code.

  * The [Resource Owner Password Credentials][oauth20-spec-grants-ropc] grant can be used when the Client is absolutely trusted. The Resource Owner transmits his credentials through the Client to the Authorization Server and receives back an Access Token.

  * [Client Credentials][oauth20-spec-grants-client-creds] can be used if the Client is also the owner of the Protected Resource and if it is acting on its own behalf.

* [Access Tokens][oauth20-spec-access-token] are credentials used to access Protected Resources. An access token is a string representing an authorization issued to the client.

* [Refresh Tokens][oauth20-spec-refresh-token] are credentials used to obtain access tokens.  Refresh tokens are issued to the client by the authorization server and are used to obtain a new access token when the current access token becomes invalid or expires, or to obtain additional access tokens with identical or narrower scope.

## OpenID Connect
* [ID Tokens][oidc-spec-terminology] are JWT that contain Claims about the Authentication event. They MAY contain other Claims. It MUST contain a number of required standard claims, and MAY contain a number of optional standard or custom claims.

## Further reading

* https://medium.com/@darutk/diagrams-of-all-the-openid-connect-flows-6968e3990660
* https://www.scottbrady91.com/OAuth/Why-the-Resource-Owner-Password-Credentials-Grant-Type-is-not-Authentication-nor-Suitable-for-Modern-Applications

[auth0-which-grant]: https://auth0.com/docs/api-auth/which-oauth-flow-to-use#is-the-client-a-native-app-or-a-spa-
[oauth20-spec-access-token]: https://tools.ietf.org/html/rfc6749#section-1.4
[oauth20-spec-grants]: https://tools.ietf.org/html/rfc6749#section-1.3
[oauth20-spec-grants-authcode]: https://tools.ietf.org/html/rfc6749#section-1.3.1
[oauth20-spec-grants-client-creds]: https://tools.ietf.org/html/rfc6749#section-1.3.4
[oauth20-spec-grants-implicit]: https://tools.ietf.org/html/rfc6749#section-1.3.2
[oauth20-spec-grants-ropc]: https://tools.ietf.org/html/rfc6749#section-1.3.3
[oauth20-spec-refresh-token]: https://tools.ietf.org/html/rfc6749#section-1.5

[oidc-spec-terminology]: https://openid.net/specs/openid-connect-core-1_0.html#Terminology
[oidc-spec-access-token]: https://openid.net/specs/openid-connect-core-1_0.html#AccessTokenDisclosure