Starting with MunkiReport v4.0.0 you have to configure the application using environment variables set in the web server or in a `.env` file in the root of the MunkiReport directory. Check `.env.example` for the syntax.

--- 

**Note: Some configurations need to be set using a** `YAML` **file**. Most notable are user accounts, dashboard layouts and module configurations.

---

**Note: When upgrading from older versions:** `config.php` is not used anymore, you need to convert your settings to `.env`

---
**Note about Docker:** Start the container with the proper env vars by using the `-e` flag or use `--env-file`. Please note that when using `--env-file` that you should not use quotes around the values as they get passed to the container.

---

### Get started `.env`

You can set the variables in `.env` by adding them line by line:

```sh
SITENAME="My Awesome MunkiReport Site"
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

The hostname of the webserver, by default automatically determined but if that does not work you can set it. No trailing slash.

```sh
WEBHOST="https://munkireport"
```

### Subdirectory

Relative to the web root, with trailing slash. If you're running munkireport from a subdirectory of a website, enter subdir path here. E.g. if munkireport is accessible here: `http://mysite/munkireport/` you should set subdirectory to `'/munkireport/'`

If you're using `.htaccess` to rewrite urls, you should change that too. The code tries to automagically determine your subdirectory, if it fails, just add the following to `.env`

```sh
SUBDIRECTORY="/your_sub_dir/"
```

### Sitename

Will appear in the title bar of your browser and as heading on each webpage.

```sh
SITENAME="MunkiReport"
```

### Hide Non-active Modules

When false, all modules will be shown in the interface, this setting defaults to true

```sh
HIDE_INACTIVE_MODULES=FALSE
```

### Authentication

Currently six authentication methods are supported.

* "LOCAL": Local Authentication (setup via .yml files in local/users)
* "NOAUTH": No authentication
* "SAML": SAML Authentication
* "LDAP": LDAP Authentication
* "AD": Active Directory Authentication also LDAP and FreeIPA
* "NETWORK": IP based network Authentication

#### Enabling authentication methods

Authentication providers are checked by specifying the type in the `AUTH_METHODS` array

```sh
AUTH_METHODS="SAML,LDAP,AD"
```

_You must specify an option with `AUTH_METHODS` to enable it!_

### Configuring Authentication Methods

#### 1. LOCAL Local Authentication accounts

Visit `/index.php?/auth/generate` and put the downloaded .yml-file into local/users/

#### 2. Don't require any authentication

Paste the following line in your `.env`:

```sh
AUTH_METHODS="NOAUTH"
```

#### 3. SAML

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

#### 4. LDAP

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

#### 5. Active Directory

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

#### FreeIPA

AUTH_AD can be used to authenticate to a FreeIPA server. The configuration can be used to authenticate to the FreeIPA demo server as described here: https://www.freeipa.org/page/Demo

```sh
AUTH_AD_SCHEMA="FreeIPA"
AUTH_AD_BASE_DN="dc=demo1,dc=freeipa,dc=org"
AUTH_AD_ACCOUNT_PREFIX="uid="
AUTH_AD_ACCOUNT_SUFFIX=",cn=users,cn=accounts,dc=demo1,dc=freeipa,dc=org"
AUTH_AD_HOSTS="ipa.demo1.freeipa.org"
AUTH_AD_ALLOWED_GROUPS="employees"
```

The user `employee` should be able to log in. The user `helpdesk` is unauthorised because it's not a member of the group `employees`

### reCaptcha

Enable reCaptcha Support on the Authentication Form
Request API keys from https://www.google.com/recaptcha

```sh
RECAPTCHA_LOGIN_PUBLIC_KEY=""
RECAPTCHA_LOGIN_PRIVATE_KEY=""
```

### Local directory

You can override the `local` directory location by setting 
```sh
LOCAL_DIRECTORY_PATH="/path/to/local/directory/"
```
in your `.env` file. This allows you to keep your local configs separate from the MunkiReport files and optionally store them in your own versioning system.

### Proxy support

If you are behind a proxy, MunkiReport may be unable to
retrieve warranty and model information from Apple.

Note that there is only authenticated proxy support for
basic authentication

```sh
PROXY_SERVER="proxy.yoursite.org" # Required
PROXY_USERNAME="proxyuser" # Optional
PROXY_PASSWORD="proxypassword" # Optional
PROXY_PORT=8888 # Optional, defaults to 8080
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