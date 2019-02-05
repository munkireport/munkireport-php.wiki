For LDAP authentication, Munkireport uses the excellent adldap2 library.
To get your authentication configured you need to the necessary settings in your `.env` file (or environment variables):

### `AUTH_AD_HOSTS` (required)
One or more LDAP servers (hostname or IP addresses) separated by a comma (,)

**Example**:
```
AUTH_AD_HOSTS=192.168.0.100, 192.168.0.101, myldap.mydomain.org
```

### `AUTH_AD_BASE_DN ` (required)
BaseDN for your directory

**Example**:
```
AUTH_AD_BASE_DN=dc=mydomain,dc=local
```


### `AUTH_AD_SCHEMA ` (optional)
LDAP Schema, defaults to `ActiveDirectory`. Other values are `FreeIPA` and `OpenLDAP`.

**Example**:
```
AUTH_AD_SCHEMA=FreeIPA
```

#### All ADLDAP configuration variables:

```
AUTH_AD_SCHEMA', 'ActiveDirectory'
AUTH_AD_ACCOUNT_PREFIX', NULL
AUTH_AD_ACCOUNT_SUFFIX', NULL
AUTH_AD_USERNAME', NULL
AUTH_AD_PASSWORD', NULL
AUTH_AD_BASE_DN', 'dc=mydomain,dc=local'
AUTH_AD_HOSTS', []
AUTH_AD_PORT', 389
AUTH_AD_FOLLOW_REFERRALS', false
AUTH_AD_USE_SSL', false
AUTH_AD_USE_TLS', false
AUTH_AD_VERSION', 3
AUTH_AD_TIMEOUT', 5
AUTH_AD_ALLOWED_USERS', []
AUTH_AD_ALLOWED_GROUPS', []
AUTH_AD_RECURSIVE_GROUPSEARCH', false
```