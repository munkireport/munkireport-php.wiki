MunkiReport uses OneLogin's SAML PHP Toolkit. This is a straightforward, modern library that is easy to integrate with MunkiReport.

## Configuration

To configure MunkiReport for SAML authentication, you need at least add the following to `.env`:

```sh
AUTH_METHODS=SAML
AUTH_SAML_SP_NAME_ID_FORMAT=urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress
AUTH_SAML_IDP_ENTITY_ID=https://app.onelogin.com/saml/metadata/xxx
AUTH_SAML_IDP_SSO_URL=https://xxx-dev.onelogin.com/trust/saml2/http-post/sso/xxx
AUTH_SAML_IDP_SLO_URL=https://xxx-dev.onelogin.com/trust/saml2/http-redirect/slo/xxx
AUTH_SAML_IDP_X509CERT=MIIDHzCCAgegAwIBAgIUF1A5OQ50ULddi80RkyMVt2S5...
```

Replace the values with the correct values for your environment.

* sp - This is the Service Provider array. You should at least add the `NameIDFormat` here. MunkiReport will automatically fill in the correct endpoints (metadata, acs and sls). You can also override `entityId` here which may be preferable over the default SP entityID.
* idp - This is the Identity Provider array. You need to add the proper connection details for your IdP.
* entityId - URI to the IdP metadata
* singleSignOnService - Array containing one or more URIs to the Single Sign On endpoints of the IdP.
* singleLogoutService - Array containing one or more URIs to the Single Sign Out endpoints of the IdP.
* x509cert - Public x509 certificate of the IdP
* disable_sso - boolean Force authentication allows you to force re-authentication of users even if the user has a SSO session at the IdP.

## Metadata

The Identity Provider needs some information from the MunkiReport SAML Service. You can generate this via this endpoint:

https://your-munkireport-server/index.php?/auth/saml/metadata

## Attribute Mapping

MunkiReport needs to know which attributes to map to `user` and to `groups`. You can add your own attribute mapping to `.env`:

```sh
AUTH_SAML_USER_ATTR=User.email
AUTH_SAML_GROUP_ATTR=memberOf # specify more attributes separated by `,`
```

## Authorization

You can handle authorization in the IdP by only allowing users and or groups to authenticate for MunkiReport. But you can also handle authorization in the SAML configuration:

```sh
AUTH_SAML_ALLOWED_USERS="your_username, another_user"
AUTH_SAML_ALLOWED_GROUPS="admingroup, servicedesk"
```

## Logout

If you can't use Single Logout, you can specify

```sh
AUTH_SAML_DISABLE_SSO=TRUE
```

This setting will use the identity provider for authentication, but not via Single Sign On. Logging out will not notify the IdP but just destroy the session.

## More information/settings

Here is the complete list of settings:

| Setting  | Default |
| ------------- | ------------- |
|AUTH_SAML_SP_NAME_ID_FORMAT|urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress|
|AUTH_SAML_SP_ENTITY_ID||
|AUTH_SAML_IDP_ENTITY_ID|https://app.onelogin.com/saml/metadata/xxxx|
|AUTH_SAML_IDP_SSO_URL|https://yourorg.onelogin.com/trust/saml2/http-post/sso/xxxx|
|AUTH_SAML_IDP_SLO_URL|https://yourorg.onelogin.com/trust/saml2/http-redirect/slo/xxxx|
|AUTH_SAML_IDP_X509CERT||
|AUTH_SAML_USER_ATTR|User.email|
|AUTH_SAML_GROUP_ATTR|['memberOf']|
|AUTH_SAML_DISABLE_SSO|false|
|AUTH_SAML_DEBUG|false|
|AUTH_SAML_SECURITY_NAME_ID_ENCRYPTED|false|
|AUTH_SAML_SECURITY_AUTHN_REQUESTS_SIGNED|false|
|AUTH_SAML_SECURITY_LOGOUT_REQUEST_SIGNED|false|
|AUTH_SAML_SECURITY_LOGOUT_RESPONSE_SIGNED|false|
|AUTH_SAML_SECURITY_SIGN_METADATA|false|
|AUTH_SAML_SECURITY_WANT_MESSAGES_SIGNED|false|
|AUTH_SAML_SECURITY_WANT_ASSERTIONS_ENCRYPTED|false|
|AUTH_SAML_SECURITY_WANT_ASSERTIONS_SIGNED|false|
|AUTH_SAML_SECURITY_WANT_NAME_ID|true|
|AUTH_SAML_SECURITY_WANT_NAME_ID_ENCRYPTED|false|
|AUTH_SAML_SECURITY_REQUESTED_AUTHN_CONTEXT|true|
|AUTH_SAML_SECURITY_WANT_XML_VALIDATION|true|
|AUTH_SAML_SECURITY_RELAX_DESTINATION_VALIDATION|false|
|AUTH_SAML_SECURITY_SIGNATURE_ALGORITHM|http://www.w3.org/2001/04/xmldsig-more#rsa-sha256|
|AUTH_SAML_SECURITY_DIGEST_ALGORITHM|http://www.w3.org/2001/04/xmlenc#sha256|
|AUTH_SAML_SECURITY_LOWERCASE_URLENCODING|false|
|AUTH_SAML_ALLOWED_USERS|[]|
|AUTH_SAML_ALLOWED_GROUPS|[]|
|AUTH_SAML_CERT_DIR|local_conf('certs/')|

See also https://github.com/onelogin/php-saml#settings
