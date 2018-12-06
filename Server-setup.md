# Server Setup

* [Server Setup](#server-setup)
    * [Requirements](#requirements)
    * [Installing MunkiReport](#installing-munkireport)
        * [Option 1 - Download Zip Archive](#option-1---download-zip-archive)
        * [Option 2 - git clone](#option-2---git-clone)
            * [Install and Run Composer](#install-and-run-composer)
    * [Run migrations](#run-migrations)
    * [Document root](#document-root)
        * [Method 1: set the right document root folder](#method-1-set-the-right-document-root-folder)
        * [Method 2: create a symbolic link](#method-2-create-a-symbolic-link)
        * [Method 3: copy the public folder](#method-3-copy-the-public-folder)
    * [Running MunkiReport from a Subdirectory](#running-munkireport-from-a-subdirectory)

MunkiReport is a PHP web application, it needs a server that can execute PHP scripts. Setting up a PHP capable webserver is beyond these instructions.

## Requirements

* Starting with MunkiReport version 3, PHP > version 7.0.27 is required.
* If using MySQL, version 5.7 or higher is recommended.
* (if installing via git) - [Composer](https://getcomposer.org/download/)

## Installing MunkiReport

* Pick or create a directory **outside** the webroot of the server to install the MunkiReport source files. You don't want the source files to be accessible via the webserver. A common location for these files would be `/usr/local/munkireport`

### Option 1 - Download Zip Archive

* Visit <https://github.com/munkireport/munkireport-php/releases/latest> to download the latest release in zip format. Unzip to the chosen source file directory.

### Option 2 - git clone

* Clone the MunkiReport repo into the chosen source file directory:

```sh
git clone https://github.com/munkireport/munkireport-php.git
```

#### Install and Run Composer

For MunkiReport to install the needed dependencies, composer must be installed. To install, follow the [composer installation instructions](https://getcomposer.org/download/). Once installed, run:

```sh
composer install --no-dev --no-suggest
```

## Run migrations

The admin must manually trigger a database migration. That can be done two ways:

**_Note: the first method does not currently work with 3.3.1. Simply continue on to serve the site and run migrations from the Admin panel_**

* Run the migration script from the munkireport-php folder on the server via CLI

```sh
php database/migrate.php
```

* In the web console access the `Admin->Database` menu and click the `Update` button.

## Document root

Now you need to make the `public` folder accessible to the web. There are a couple of ways to achieve that:

### Method 1: set the right document root folder

In your webserver configuration file, set [/path/to/munkireport/public] as the document root.

**Pros:** this is the easiest and safest method.  
**Cons:** you need to be allowed to choose the document root folder, serving multiple apps from subdirectories is harder

### Method 2: create a symbolic link

Using the terminal, create a symbolic in your web directory that points to [/path/to/munkireport/public]

For example:

```sh
ln -s /usr/local/munkireport/public /var/www/report
```

**Pros:** safe and quite easy and allows you to serve MunkiReport from a subdirectory.  
**Cons:** you need to be able to create symbolic links

### Method 3: copy the public folder

You can copy the public folder to the web root and change `index.php` so it can find the MunkiReport source directory:

In `index.php`:

```php
define('APP_ROOT', dirname(PUBLIC_ROOT) . '/' );
```

needs to be changed to

```php
define('APP_ROOT', '/path/to/munkireport/' );
```

**Pros:** safe and applicable on most hosting services.  
**Cons:** you will need to do this again when upgrading (files in `public` may have changed)

After you have setup the document root, you should be able to visit your MunkiReport server with a web browser. MunkiReport will complain about a missing config file, but we'll address that in the next section.

Follow the wiki article on [[Server Configuration]] to create the needed configuration files.
To see more advanced server setups, read the [[Server Setup Advanced]] wiki page.

## Running MunkiReport from a Subdirectory

MunkiReport should able to detect if it is running from a subdirectory. If automatic detection fails, you can also specify the subdirectory in `.env`.
So if you want to run MunkiReport from http://munki.mysite.org/report/
add the following to `.env`:

```sh
SUBDIRECTORY="/report/"
```