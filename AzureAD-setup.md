## AzureAD - Munkireport SAML config

(Visit https://your-munkireport-server/index.php?/auth/saml/metadata to get additional information for your config)

### In AzureAD
* Visit https://portal.azure.com
* Click “Enterprise applications”
* Click “New Application”
* Select “Non-gallery application”
* Enter a Name, e.g. Munkireport
* Optional: Under "Properties" change the logo and select a [fitting](https://avatars3.githubusercontent.com/u/5647483?s=400&v=4) one.
* Click “Single sign-on” and choose SAML
* Under “Basic SAML Configuration”
    * Identifier (Entity ID): domain.com/auth/saml/metadata
    * Reply URL (Assertion Consumer Service URL): domain.com/auth/saml/acs
    * Logout Url: domain.com/auth/saml/sls
* Under “Set up Munkireport” you need to note the following information for your .env file in Munkireport (see below)
    * _Login URL_
    * _Azure AD Identifier_
    * _Logout URL_
    * In additional you need your certificate. (I tried the certificate in RAW but it didn’t work for me. So download the _Federation Metadata XML_ and export the certificate behind `<X509Data><X509Certificate>` and copy the whole content between the keys.
* Left choose “Users and groups”
    * Add users or groups who can have access. So it is not necessary to control access from your env file as described [here](https://github.com/munkireport/munkireport-php/wiki/SAML-authentication#authorization).

### In your config file

In your Munkireport config.env add 
```
AUTH_METHODS=SAML
AUTH_SAML_SP_NAME_ID_FORMAT=urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress
AUTH_SAML_IDP_ENTITY_ID=<Azure AD Identifier from your Azure application>
AUTH_SAML_IDP_SSO_URL=<Login URL from your Azure application>
AUTH_SAML_IDP_SLO_URL= <Logout URL from your Azure application>
AUTH_SAML_IDP_X509CERT=<YOUR CERTIFICATE>
AUTH_SAML_USER_ATTR=http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name #this was necessary, it didn’t work without, no clue why.
```

Visit your munkireport url, it should forward you directly to Microsoft. Enter your credentials (and maybe your MFA). That's it. 
(Note: It is not working, if u use [passwordless login](https://www.microsoft.com/en-us/security/business/identity/passwordless))

For debugging use: `AUTH_SAML_DEBUG=TRUE`