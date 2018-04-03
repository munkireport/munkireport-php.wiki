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

## Install dependencies

MunkiReport V3 uses a dependency manager called `composer`. Make sure you have composer installed in the munkireport-php directory before you proceed. Instructions on how to install composer can be found on the [Composer Website](https://getcomposer.org/doc/00-intro.md). After you have installed composer on your system, run the following from the munkireport-php directory:

```sh
php composer install --no-dev --no-suggest --optimize-autoloader
```

This will download and install all the dependencies for MunkiReport in a `vendor` directory in munkireport-php and generate the autoload files.

## Database configuration

MunkiReport V3 switches to the eloquent database framework. This framework needs a different db configuration than the previous PDO config. See config_default.php for examples like below:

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
    'host'      => 'your.mysql.hostname',
    'port'      => 3306,
    'database'  => 'munkireport',
    'username'  => 'munkireport_user',
    'password'  => 'munkireport_pass',
    'charset' => 'utf8mb4',
    'collation' => 'utf8mb4_unicode_ci',
    'strict' => true,
    'engine' => 'InnoDB',
];
```

## Migrate the database

The database migration method has changed in version 3.  Previously, database changes would happen automatically when a client would upload new data or when accessing a view that needed changes in the web interface. That is no longer the case. 

The config.php value to allow migrations (`$conf['allow_migrations'] = TRUE;`) is no longer respected and can be removed as of v3.

The admin must manually trigger a database migration. That can be done two ways.
1) Run the migration script from the munkireport-php folder on the server via CLI

```
php database/migrate.php
```
2) In the web console access the `Admin->Database` menu and click the `Update` button.

## Custom CSS and Javascript Overrides

If you have custom CSS or Javascript overrides in use there may be some configuration changes to make in config.php and the file structure.  There are two options:
1. Place your custom files in a web accessible location, outside of the munkireport-php folder structure and change your configuration settings to access it directly:

```
$conf['custom_css'] = 'https://server.com/some/accessible/url/custom.css';
$conf['custom_js'] = 'https://server.com/some/accessible/url/custom.js';
```
2. Store the custom files in their current location or somewhere accessible the server and add a symlink to the files in the public folder. For this example say your custom files are stored in the directory `munkireport-php/custom/`

```
cd munkireport-php/public
ln -s ../custom/custom.css custom.css
ln -s ../custom/custom.js custom.js
```
The config.php setting in this instance would be the following since the symlinks are in the root of the public folder:
```
$conf['custom_css'] = '/custom.css';
$conf['custom_js'] = '/custom.js';
```

## Maintenance Mode

Before you migrate the database it is advised to put munkireport into maintenance mode. This will prevent the clients from adding content to the database.

[[Maintenance Mode]]