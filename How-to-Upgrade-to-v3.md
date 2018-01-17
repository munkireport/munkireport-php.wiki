Munkireport-php version 3 introduces a significant change to the asset structure to allow munkireport-php to be hosted more securely.  Previously, the entire munkireport-php directory had to be in the web root of the webserver to function.  Now, changes have been made to allow the hosting of the munkireport-php instance from just the `public` folder inside of munkireport-php.  To take advantage of these security changes see the following common scenarios when updating:

## Apache on macOS

### In-Place Upgrade
An In-Place upgrade will allow you to keep the existing URL structure you have today but incorporate the security changes. There is no need to adjust apache config changes with this method. Note: this method relies on .htaccess URL rewrites provided in the updated code to redirect traffic accordingly.

After following the instructions on [[How to Upgrade]] to update the code, you can do the following:
1. Move the existing munkireport-php folder to a directory outside of the hosted webroot.  
```
mv /var/www/webroot/munkireport-php /Volumes/SecureConnectedStorage/munkireport-php
```
2. Create a symlink of the munkireport-php public folder from the new location to the webroot location. Name the link the same as the folder name of munkireport-php when it was in the webroot. 
```
ln -s /Volumes/SecureConnectedStorage/munkireport-php/public /var/www/webroot/munkireport-php
```

### Apache configuration
The following changes can be made to the apache configuration to change where the webroot of munkireport-php is hosted from.

```apache
<VirtualHost *:80>
  ServerAdmin webmaster@example.com
  ServerName  munkireport-php.example.com
  ServerAlias munkireport-php.example.com

  AddDefaultCharset utf-8
  DocumentRoot /srv/munkireport-php/public
    <Directory />
        Options FollowSymLinks
    </Directory>
  LogLevel warn
  CustomLog /var/log/apache2/munkireport-php.example.com-access.log combined
  ErrorLog /var/log/apache2/munkireport-php.example.com-error.log
</VirtualHost>
```

### nginx configuration

A Sample location block for NGINX
```
  location /munkireport-php/ {
    #If you are hosting outside of webroot
    alias /media/Data/munkireport-php/public;
    autoindex on;
    location ~* \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
        fastcgi_param SCRIPT_FILENAME  /media/Data/$fastcgi_script_name;
      }
  }
```


## Database configuration

MunkiReport V3 switches to the eloquent database framework. This framework needs a different db configuration than the previous PDO config.

### SQLite

SQLite is configured by default. You can override the path to the database file:

```php
$conf['connection'] = [
    'driver'    => 'sqlite',
    'database'  => 'path/to/db.sqlite',
];
```

### MySQL

```php
$conf['connection'] = [
    'driver'    => 'mysql',
    'host'      => '127.0.0.1',
    'database'  => 'munkireport',
    'username'  => 'munkireport',
    'password'  => 'munkireport',
];
```

## Maintenance Mode

Before you migrate the database it is advised to put munkireport into maintenance mode. This will prevent the clients from adding content to the database.

[[Maintenance Mode]]