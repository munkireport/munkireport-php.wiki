# Server Configuration

* [Server Configuration](#server-configuration)
    * [Configuration Settings (formerly set in `config.php`)](#configuration-settings-formerly-set-in-configphp)
        * [How to Convert to `.env`](#how-to-convert-to-env)
            * [Using `.env` with Modules](#using-env-with-modules)
    * [Variables](#variables)
        * [Database](#database)
        * [Index page](#index-page)
        * [Uri protocol](#uri-protocol)
        * [HTTP host](#http-host)
        * [Subdirectory](#subdirectory)
        * [Sitename](#sitename)
        * [Hide Non-active Modules](#hide-non-active-modules)
        * [Authentication](#authentication)
            * [Installing adldap (required for AD and LDAP)](#installing-adldap-required-for-ad-and-ldap)
            * [Installing onelogin/php-saml (required for SAML)](#installing-oneloginphp-saml-required-for-saml)
                * [Notes about versions](#notes-about-versions)
            * [Enabling authentication methods](#enabling-authentication-methods)
        * [Configuring Authentication Methods](#configuring-authentication-methods)
            * [(default) Local Authentication accounts](#default-local-authentication-accounts)
            * [1. Don't require any authentication](#1-dont-require-any-authentication)
            * [2. SAML](#2-saml)
            * [3. LDAP](#3-ldap)
            * [4. Active Directory](#4-active-directory)
        * [reCaptcha](#recaptcha)
        * [Role Based Authorization](#role-based-authorization)
        * [Roles](#roles)
        * [Local groups](#local-groups)
        * [Business Units](#business-units)
        * [Force secure connection when authenticating](#force-secure-connection-when-authenticating)
        * [VNC and SSH links, optional links in the client detail view](#vnc-and-ssh-links-optional-links-in-the-client-detail-view)
        * [Google Maps](#google-maps)
        * [Curl](#curl)
        * [Modules](#modules)
            * [deploystudio](#deploystudio)
            * [disk_report](#diskreport)
            * [displays_info history option](#displaysinfo-history-option)
            * [fonts](#fonts)
    * [Composer Settings](#composer-settings)
        * [`composer.local.json` example:](#composerlocaljson-example)
        * [Module installation overview:](#module-installation-overview)

## Configuration Settings (formerly set in `config.php`)

You have to move your configuration into a `.env` file in the root of the munkireport directory. There is an example configuration included at `.env.example`.

Not all settings can be set in the `.env` file.
A `config.php` is currently still required for managing the following settings:

* local auth
* encryption key
* dashboard layout

---

**Note about upgrading from older versions:** If you have copied `config_default.php` previously, ensure that you _at least_

* update your `config.php` first line from:
`<?php if ( ! defined( 'KISS' ) ) exit;` to `<?php`
* remove the line:
`$conf['module_path'] = APP_ROOT . "/vendor/munkireport/";`

It has been common practice to copy `config_default.php` to `config.php` and to edit those things that need changed. **_This is no longer the case and can cause unintended consequences_** because of the changes to the way MunkiReport manages settings. **Clear out any old default settings from `config.php`.**

---
**Note about Docker:** Start the container with the proper env vars by using the `-e` flag.

---

### How to Convert to `.env`

Munkireport is using [phpdotenv](https://github.com/vlucas/phpdotenv) to load environment variables. The `config_default.php` file is currently loading variables from `.env` if they are available, or falling back to the default value referenced in `config_default.php`.
An item in the v3.3 `config_default.php` looks something like this:

```sh
$conf['sitename'] = env('SITENAME', 'MunkiReport'); \\ Default value is 'MunkiReport'
```

where `SITENAME ` is the item that will be loaded from the `.env` file:

```sh
SITENAME="My Awesome MunkiReport Site"
```

#### Using `.env` with Modules

Because the items in the `.env` file are global variables, developers can specify any variable in their module
and recall the same way that the `config_default.php` file does. It is recommended when creating modules that require sensitive credentials to utilize this method.

Example in `module_model.php`:

```sh
$micromdm_api_key = env('MICROMDMAPI_KEY');
```

Example in `.env`:

```sh
MICROMDM_API_KEY='super secret passcode'
```

## Variables

### Database

```sh
# SQLite
CONNECTION_DRIVER="sqlite"
CONNECTION_DATABASE="db/db.sqlite"
# MySQL
CONNECTION_DRIVER="mysql"
CONNECTION_HOST="127.0.0.1"
CONNECTION_PORT=3306
CONNECTION_DATABASE="munkireport"
CONNECTION_USERNAME="root"
CONNECTION_PASSWORD=""
CONNECTION_CHARSET="utf8mb4"
CONNECTION_COLLATION="utf8mb4_unicode_ci"
CONNECTION_STRICT=TRUE
CONNECTION_ENGINE="InnoDB"
```

### Index page

Default is `index.php?` which is the most compatible form. You can leave it blank if you want nicer looking urls. You will need a server which honors `.htaccess` (Apache) or figure out how to rewrite urls in the server of your choice.

```sh
INDEX_PAGE="index.php?"
```

### Uri protocol

`$_SERVER` variable that contains the correct request path, e.g. `REQUEST_URI`, `QUERY_STRING`, `PATH_INFO`, etc. Defaults to `AUTO`.

```sh
URI_PROTOCOL="AUTO"
```

### HTTP host

The hostname of the webserver, default automatically determined. No trailing slash.

```sh
WEBHOST="https://munkireport"
```

### Subdirectory

Relative to the web root, with trailing slash. If you're running munkireport from a subdirectory of a website, enter subdir path here. E.g. if munkireport is accessible here: `http://mysite/munkireport/` you should set subdirectory to `'/munkireport/'`

If you're using `.htaccess` to rewrite urls, you should change that too. The code below is for automagically determining your subdirectory, if it fails, just add `$conf['subdirectory'] = '/your_sub_dir/'` in `config.php`

```sh
WEBHOST="https://munkireport"
```

### Sitename

Will appear in the title bar of your browser and as heading on each webpage.

```sh
SITENAME="MunkiReport"
```

### Hide Non-active Modules

When false, all modules will be shown in the interface.

```sh
HIDE_INACTIVE_MODULES=TRUE
```

### Authentication

Currently five authentication methods are supported.

* Local Authentication (setup in `config.php`)
* "NOAUTH": No authentication
* "SAML": SAML Authentication
* "LDAP": LDAP Authentication
* "AD": Active Directory Authentication

#### Installing adldap (required for AD and LDAP)

`adldap` is an optional composer package that must be installed. Add it to `composer.local.json` or create a `composer.local.json` with the following command:

```sh
COMPOSER=composer.local.json composer require adldap2/adldap2:^8.0
```

#### Installing onelogin/php-saml (required for SAML)

`php-saml` is an optional composer package that must be installed. Add it to `composer.local.json` or create a `composer.local.json` with the following command:

```sh
COMPOSER=composer.local.json composer require onelogin/php-saml:^2.14
```

##### Notes about versions

Some have reported issues with adldap v8.x and have moved to v9.x, but this move does require editing the option names in `config/auth_ad.php`

* domain_controllers -> hosts
* admin_username -> username
* admin_password -> password

#### Enabling authentication methods

Authentication providers are checked by specifying the type in the `AUTH_METHODS` array

```sh
AUTH_METHODS="SAML,LDAP,AD"
```

_You must specify an option with `AUTH_METHODS` to enable it!_

### Configuring Authentication Methods

#### (default) Local Authentication accounts

Visit `/index.php?/auth/generate` and paste the result in your `config.php`.

#### 1. Don't require any authentication

Paste the following line in your `.env`:

```sh
AUTH_METHODS="NOAUTH"
```

#### 2. SAML

```sh
AUTH_SAML_SP_NAME_ID_FORMAT
AUTH_SAML_IDP_ENTITY_ID
AUTH_SAML_IDP_SSO_URL
AUTH_SAML_IDP_SLO_URL
AUTH_SAML_IDP_X509CERT
AUTH_SAML_GROUP_ATTR
AUTH_SAML_USER_ATTR
AUTH_SAML_ALLOWED_USERS
AUTH_SAML_ALLOWED_GROUPS
AUTH_SAML_DISABLE_SSO
AUTH_SAML_DEBUG
AUTH_SAML_SECURITY_NAME_ID_ENCRYPTED
AUTH_SAML_SECURITY_AUTHN_REQUESTS_SIGNED
AUTH_SAML_SECURITY_LOGOUT_REQUEST_SIGNED 
AUTH_SAML_SECURITY_LOGOUT_RESPONSE_SIGNED
AUTH_SAML_SECURITY_SIGN_METADATA
AUTH_SAML_SECURITY_WANT_MESSAGES_SIGNED
AUTH_SAML_SECURITY_WANT_ASSERTIONS_ENCRYPTED
AUTH_SAML_SECURITY_WANT_ASSERTIONS_SIGNED
AUTH_SAML_SECURITY_WANT_NAME_ID
AUTH_SAML_SECURITY_WANT_NAME_ID_ENCRYPTED
AUTH_SAML_SECURITY_REQUESTED_AUTHN_CONTEXT
AUTH_SAML_SECURITY_WANT_XML_VALIDATION
AUTH_SAML_SECURITY_RELAX_DESTINATION_VALIDATION
AUTH_SAML_SECURITY_SIGNATURE_ALGORITHM
AUTH_SAML_SECURITY_DIGEST_ALGORITHM
AUTH_SAML_SECURITY_LOWERCASE_URLENCODING
```

#### 3. LDAP

At least fill in these items in `.env`:

```sh
AUTH_LDAP_SERVER="ldap.server.local"
# The search base for user objects (formerly usertree)
AUTH_LDAP_USER_BASE="cn=users,dc=server,dc=local"
# The search base for group objects
AUTH_LDAP_GROUP_BASE="cn=groups,dc=server,dc=local"
# LDAP Users and Groups that are allowed to access MunkiReport
AUTH_LDAP_ALLOWED_USERS="user1,user2"
AUTH_LDAP_ALLOWED_GROUPS="group1,group2"
```

Optional items:

```sh
AUTH_LDAP_PORT=389
AUTH_LDAP_VERSION=3
AUTH_LDAP_USE_STARTTLS=FALSE
AUTH_LDAP_FOLLOW_REFERRALS=FALSE
AUTH_LDAP_BIND_DN=""
AUTH_LDAP_BIND_PASSWORD=""
AUTH_LDAP_DEREF=0
# Use Debugging
AUTH_LDAP_DEBUG=FALSE
# The LDAP filter to use for user objects
AUTH_LDAP_USER_FILTER="(&(uid=%{user})(objectClass=posixAccount))"
AUTH_LDAP_USER_SCOPE="sub"
# The LDAP filter to use for group objects
AUTH_LDAP_GROUP_FILTER="(&(objectClass=posixGroup)(memberUID=%{uid}))"
AUTH_LDAP_GROUP_SCOPE="sub"
AUTH_LDAP_GROUP_KEY="cn"
```

#### 4. Active Directory

Fill the needed and include the lines in your `.env`, e.g:

```sh
AUTH_AD_ACCOUNT_SUFFIX="@mydomain.local"
AUTH_AD_BASE_DN="dc=mydomain,dc=local"
AUTH_AD_DOMAIN_CONTROLLERS="dc01.mydomain.local,dc02.mydomain.local"
AUTH_AD_ADMIN_USERNAME=""
AUTH_AD_ADMIN_PASSWORD=""
AUTH_AD_ALLOWED_USERS="user1,user2"
AUTH_AD_ALLOWED_GROUPS="group1,group2"
AUTH_AD_RECURSIVE_GROUPSEARCH=FALSE
```

### reCaptcha

Enable reCaptcha Support on the Authentication Form
Request API keys from https://www.google.com/recaptcha

```sh
RECAPTCHA_LOGIN_PUBLIC_KEY=""
RECAPTCHA_LOGIN_PRIVATE_KEY=""
```

### Role Based Authorization

Authorize actions by listing roles appropriate array. Don't change these unless you know what you're doing, these roles are also used by the Business Units.

```sh
AUTHORIZATION_DELETE_MACHINE="user1,user2"
AUTHORIZATION_GLOBAL="admin1,admin2"
```

### Roles

Add users or groups to the appropriate roles array.

```sh
ROLES_ADMIN="*"
```

### Local groups

Create local groups, add users to groups.

```sh
GROUPS_ADMIN_USERS="user1,user2"
```

### Business Units

Set to `TRUE` to enable Business Units. For more information, see `docs/business_units.md`.

```sh
ENABLE_BUSINESS_UNITS=TRUE
```

### Force secure connection when authenticating

Set this value to `TRUE` to force https when logging in. This is useful for sites that serve MR both via http and https.

```sh
AUTH_SECURE=TRUE
```

### VNC and SSH links, optional links in the client detail view

If you want to have link that opens a screensharing or SSH connection to a client, enable these settings. If you don't want the links, set either to an empty string.

```sh
VNC_LINK="vnc://%s:5900"
SSH_LINK="ssh://adminuser@%s"
```

### Google Maps

To plot the location, you need to use the google maps API. To use the API you should obtain an API key. Without it, you may get blank maps and js errors.

Obtain an API Key at the google site:
https://console.developers.google.com/flows/enableapi?apiid=maps_backend&keyType=CLIENT_SIDE&reusekey=true
And choose - Create browser API key

```sh
GOOGLE_MAPS_API_KEY=""
```

### Curl

Define path to the curl binary and add options this is used by the installer script. Override to use custom path and add or remove options, some environments may need to add "--insecure" if the servercertificate is not to be checked.

```sh
CURL_CMD_FLAGS="--fail --silent --show-error"
CURL_CMD="/usr/bin/curl"
```

### Modules

By default munkireport will only install 3 basic reporting modules: munkireport, managed installs and disk_report. If you want the client to report on more items, visit:

http://example.com/index.php?/install/dump_modules/env

Paste the resulting MODULES="..." in your .env file. Remove items that you don't need reporting on from the array (e.g. servermetrics, certificate and service only make sense when installed on a client that runs Mac OS X server).

An empty list installs only the basic reporting modules, Machine and Reportdata.

```sh
MODULES='disk_report,munkireport,displays_info,network'
```

#### deploystudio

```sh
DEPLOYSTUDIO_ENABLE=FALSE
DEPLOYSTUDIO_SERVER="https://deploystudio.apple.com:60443" # no trailing slash
DEPLOYSTUDIO_USERNAME=deploystudio_user
DEPLOYSTUDIO_PASSWORD=deploystudio_password
```

#### disk_report

Thresholds for disk report widget. There are two settings: 

* free gigabytes below which the level is set to 'danger'
* free gigabytes below which the level is set as 'warning'

If there are more free bytes, the level is set to 'success'

```sh
DISK_REPORT_THRESHOLD_WARNING=10
DISK_REPORT_THRESHOLD_DANGER=5
```

#### displays_info history option

By default this module overrides the information of a client computer on each client's report submission.

If you would like to keep displays information until the display is seen again on a different computer use:

```sh
DISPLAYS_INFO_KEEP_PREVIOUS=TRUE
```

When not configured, or if set to `FALSE`, the default behavior applies.

#### fonts

By default the fonts module will collect information on all fonts.
Setting fonts_system to FALSE will skip all system fonts in /System/Library/Fonts.

```sh
FONTS_SYSTEM=TRUE
```

More to come.

## Composer Settings

Starting with version 3, a composer file was created to manage the dependencies of the project. With 3.3, the modules are now a part of the dependencies which makes managing the composer file more important.

`composer.json` should now be considered the default values of the project and any alterations should begin to be placed in `composer.local.json`. 

### `composer.local.json` example:

```json
{
    "require": {
        "adldap2/adldap2": "^8.0"
    }
}
```

To create this file and load into project, simply run the following command:

```sh
COMPOSER=composer.local.json composer require adldap2/adldap2:^8.0
composer dumpautoload --no-dev
```

### Module installation overview:

A module creator can now create modules in a dedicated repo. To make them available with composer a packagist account must be created and linked to their GitHub account. Once linked, creating releases in the module will automatically create a package that can be installed in `composer.local.json`.

Example: https://packagist.org/packages/joncrain/mr-manifests

```sh
COMPOSER=composer.local.json composer require joncrain/mr-manifests:^1.0
composer dumpautoload --no-dev
```

To include packages in the [munkireport project](https://packagist.org/packages/munkireport/) submit a request to @bochoven.