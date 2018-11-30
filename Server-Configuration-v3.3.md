It is recommended that configuration be moved into a `.env` file in the root of the munkireport directory. There is an example configuration included at `.env.example`.

Not all settings can be set in the `.env` file. 
A `config.php` is currently still required for the following settings:
* local auth
* encryption key
* dashboard layout

Do not modify the config_default.php values. Your config.php should only contain changes you want to override from the default. 

### Notes about upgrading from older versions

If you have copied `config_default.php` previously, ensure that you 
* update your config.php first line from:
`<?php if ( ! defined( 'KISS' ) ) exit;` to `<?php`
* remove the line:
`$conf['module_path'] = APP_ROOT . "/vendor/munkireport/";`

### Database

```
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

```
INDEX_PAGE="index.php?"
```

### Uri protocol

`$_SERVER` variable that contains the correct request path, e.g. `REQUEST_URI`, `QUERY_STRING`, `PATH_INFO`, etc. Defaults to `AUTO`.

```
URI_PROTOCOL="AUTO"
```

### HTTP host

The hostname of the webserver, default automatically determined. No trailing slash.

```
WEBHOST="https://munkireport"
```

### Subdirectory

Relative to the webroot, with trailing slash. If you're running munkireport from a subdirectory of a website, enter subdir path here. E.g. if munkireport is accessible here: `http://mysite/munkireport/` you should set subdirectory to `'/munkireport/'`

If you're using `.htaccess` to rewrite urls, you should change that too. The code below is for automagically determining your subdirectory, if it fails, just add `$conf['subdirectory'] = '/your_sub_dir/'` in `config.php`

```
WEBHOST="https://munkireport"
```

### Sitename

Will appear in the title bar of your browser and as heading on each webpage.

```
SITENAME="MunkiReport"
```

### Hide Non-active Modules

When false, all modules will be shown in the interface like
	in the 'Listings' menu.

```
HIDE_INACTIVE_MODULES=TRUE
```

### Authentication

Currently four authentication methods are supported.
- "NOAUTH": No authentication
- "LDAP": LDAP Authentication
- "AD": Active Directory Authentication
- Any combination of the above, comma separated.

Authentication providers are checked in this order:
- Noauth
- Generated local user
- LDAP
- Active Directory

#### 1. Don't require any authentication

Paste the following line in your `.env`:
```
AUTH_METHODS="NOAUTH"
```

#### 2. (default) Local accounts

Visit `/index.php?/auth/generate` and paste the result in your `config.php`.

#### 3. LDAP

At least fill in these items in `.env`:

```
AUTH_LDAP_SERVER="ldap.server.local"
# The search base for user objects (formerly usertree)
AUTH_LDAP_USER_BASE="cn=users,dc=server,dc=local"
# The search base for group objects
AUTH_LDAP_GROUP_BASE="cn=groups,dc=server,dc=local"
# LDAP Users and Groups that are allowed to access MunkiReport
AUTH_LDAP_ALLOWED_USERS="user1,user2"
AUTH_LDAP_ALLOWED_GROUPS="group1,group2"
```

Optional items: see `.env.example`
```
# The LDAP server hostname or IP address
AUTH_LDAP_SERVER="ldap.server.local"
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

```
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

```
RECAPTCHA_LOGIN_PUBLIC_KEY=""
RECAPTCHA_LOGIN_PRIVATE_KEY=""
```

### Role Based Authorization

Authorize actions by listing roles appropriate array. Don't change these unless you know what you're doing, these roles are also used by the Business Units.

```
AUTHORIZATION_DELETE_MACHINE="user1,user2"
AUTHORIZATION_GLOBAL="admin1,admin2"
```

### Roles

Add users or groups to the appropriate roles array.

```
ROLES_ADMIN="*"
```

### Local groups

Create local groups, add users to groups.

```
GROUPS_ADMIN_USERS="user1,user2"
```

### Business Units

Set to `TRUE` to enable Business Units. For more information, see `docs/business_units.md`.

```
ENABLE_BUSINESS_UNITS=TRUE
```

### Force secure connection when authenticating

Set this value to `TRUE` to force https when logging in. This is useful for sites that serve MR both via http and https.

```
AUTH_SECURE=TRUE
```

### VNC and SSH links, optional links in the client detail view

If you want to have link that opens a screensharing or SSH connection to a client, enable these settings. If you don't want the links, set either to an empty string.

```
VNC_LINK="vnc://%s:5900"
SSH_LINK="ssh://adminuser@%s"
```

### Google Maps

To plot the location, you need to use the google maps API. To use the API you should obtain an API key. Without it, you may get blank maps and js errors.

Obtain an API Key at the google site:
https://console.developers.google.com/flows/enableapi?apiid=maps_backend&keyType=CLIENT_SIDE&reusekey=true
And choose - Create browser API key

```
GOOGLE_MAPS_API_KEY=""
```

### Curl

Define path to the curl binary and add options
this is used by the installer script.
Override to use custom path and add or remove options, some environments
may need to add "--insecure" if the servercertificate is not to be
checked.

```
CURL_CMD_FLAGS="--fail --silent --show-error"
CURL_CMD="/usr/bin/curl"
```

### Modules

By default munkireport will only install 3 basic reporting modules: munkireport, managed installs and disk_report. If you want the client to report on more items, visit:

http://example.com/index.php?/install/dump_modules/env

Paste the resulting MODULES="..." in your .env file. Remove items that you don't need reporting on from the array (e.g. servermetrics, certificate and service only make sense when installed on a client that runs Mac OS X server).

An empty list installs only the basic reporting modules, Machine and Reportdata.

```
MODULES='disk_report,munkireport,displays_info,network'
```

#### deploystudio
```
DEPLOYSTUDIO_ENABLE=FALSE
DEPLOYSTUDIO_SERVER="https://deploystudio.apple.com:60443" # no trailing slash
DEPLOYSTUDIO_USERNAME=deploystudio_user
DEPLOYSTUDIO_PASSWORD=deploystudio_password
```

#### disk_report

Thresholds for disk report widget. There are two settings: 
- free gigabytes below which the level is set to 'danger'
- free gigabytes below which the level is set as 'warning'
If there are more free bytes, the level is set to 'success'

```
DISK_REPORT_THRESHOLD_WARNING=10
DISK_REPORT_THRESHOLD_DANGER=5
```

#### displays_info history option

By default this module overrides the information of a client computer on each client's report submission.

If you would like to keep displays information until the display is seen again on a different computer use:

```
DISPLAYS_INFO_KEEP_PREVIOUS=TRUE
```
When not configured, or if set to `FALSE`, the default behaviour applies.

#### fonts

By default the fonts module will collect information on all fonts.
Setting fonts_system to FALSE will skip all system fonts in /System/Library/Fonts.

```
FONTS_SYSTEM=TRUE
```

#### Unit of temperature °C or °F

Unit of temperature, possible values: F for Fahrenheit, C for Celsius

```
$conf['temperature_unit'] = 'F';
```

When not configured, the default behaviour applies. By default temperature units are displayed in Celsius °C.

Example:

```
$conf['temperature_unit'] = 'F';
```

### Client passphrases

List of passphrases that the client can use to authenticate

On the client:

`defaults write /Library/Preferences/MunkiReport Passphrase 'secret1'`

On the server:

```
$conf['client_passphrases'] = array('secret1', 'secret2');
```

Default:

```
$conf['client_passphrases'] = array();
```

### Proxy settings

If you are behind a proxy, MunkiReport may be unable to retrieve warranty and model information from Apple.

Note that there is only authenticated proxy support for basic authentication.

```
$conf['proxy']['server'] = 'proxy.yoursite.org'; // Required
$conf['proxy']['username'] = 'proxyuser'; // Optional
$conf['proxy']['password'] = 'proxypassword'; Optional
$conf['proxy']['port'] = 8080; // Optional, defaults to 8080
```

Example:

```
$conf['proxy']['server'] = 'proxy.yoursite.org';
```

### Request timeout

Timeout for retrieving warranty and model information from Apple.

Timeout in seconds.

Default:

```
$conf['request_timeout'] = 5;
```

### Dashboard - IP Ranges

Plot IP ranges by providing an array with labels and a partial IP address. Specify multiple partials in array if you want to group them together. The IP adress part is queried with SQL LIKE

Examples:

```
$conf['ip_ranges']['MyOrg'] = '100.99.';
$conf['ip_ranges']['AltLocation'] = array('211.88.12.', '211.88.13.');
```

Default:

```
$conf['ip_ranges'] = array();
```

### Dashboard - VLANS

Plot VLANS by providing an array with labels and a partial IP address of the routers. Specify multiple partials in array if you want to group them together. The router IP address part is queried with SQL LIKE

Examples:

```
$conf['ipv4routers']['Wired'] = '211.88.10.1';
$conf['ipv4routers']['WiFi'] = array('211.88.12.1', '211.88.13.1');
$conf['ipv4routers']['Private range'] = array('10.%', '192.168.%',
 	'172.16.%',
 	'172.17.%',
 	'172.18.%',
 	'172.19.%',
 	'172.2_.%',
 	'172.30.%',
 	'172.31.%', );
$conf['ipv4routers']['Link-local'] = array('169.254.%');
```

### Apps Version Report

List of applications, by name, that you want to see in the apps version report. If this is not set the report page will appear empty. This is case insensitive but must be an array.

E.g.:

```
$conf['apps_to_track'] = array('Flash Player', 'Java', 'Firefox', 'Microsoft Excel');
```

Default:

```
$conf['apps_to_track'] = array('Safari');
```

The **%** character can be used as a wildcard when matching an application name. Useful for Adobe Creative Cloud apps that contain the year in the name.:

```
$conf['apps_to_track'] = array('Adobe Illustrator %', 'Adobe InDesign %', Adobe Photoshop %');
```

### Disk Report Widget Thresholds

Thresholds for disk report widget. This array holds two values:

* free gigabytes below which the level is set to 'danger'
* free gigabytes below which the level is set as 'warning'

If there are more free bytes, the level is set to 'success'

Default:

```
$conf['disk_thresholds'] = array('danger' => 5, 'warning' => 10);
```

### App settings

If the webapp is in a different directory as index.php, adjust the variables below. For enhanced security it is advised to put the webapp in a directory that is not visible to the internet.

Default:

```
// Path to system folder, with trailing slash
$conf['system_path'] = APP_ROOT.'/system/';

// Path to app folder, with trailing slash
$conf['application_path'] = APP_ROOT.'/app/';

// Path to view directory, with trailing slash
$conf['view_path'] = $conf['application_path'].'views/';

// Path to controller directory, with trailing slash
$conf['controller_path'] = $conf['application_path'].'controllers/';

// Path to modules directory, with trailing slash
$conf['module_path'] = $conf['application_path'] . "modules/";

// Routes
$conf['routes'] = array();
$conf['routes']['module(/.*)?']	= "module/load$1";
```

### Timezone

See http://www.php.net/manual/en/timezones.php for valid values.

Default:

```
$conf['timezone'] = @date_default_timezone_get();
```

### Custom css and js

If you want to override the default css or default js, you can specify a custom file that will be included in the header (css) and footer (js):

Example:

```
$conf['custom_css'] = '/custom.css';
$conf['custom_js'] = '/custom.js';
```

### Debugging

If set to `TRUE`, will deliver debugging messages in the page. Set to `FALSE` in a production environment.

Default:

```
$conf['debug'] = FALSE;
```