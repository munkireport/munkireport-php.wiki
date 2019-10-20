MunkiReport is database agnostic, which means that you could store the data in a variety of database engines (MySQL or Sqlite are currently supported). The database consists of tables, each with their own set of data.
All tables in MunkiReport are created using a model. Models live either in /app/models or are available as /module/module_name/module_name_model.php If you inspect the model file, you can figure out what the name of the table is, and which columns are available.

## SQLite

### Setup

By default, MunkiReport installs with SQLite enabled. The database is stored in `app/db/db.sqlite`

### Configuration

Available variables include the following:

```sh
CONNECTION_DRIVER="sqlite"
CONNECTION_DATABASE="db/db.sqlite"
```

You should only need to change this value if you want to move your db to a non-standard location.

### Securing the Database

MunkiReport ships with an `.htaccess` file that should protect the app directory on an Apache web server. It also contains a `web.config` file that should do the same on an IIS web server. But web servers are complex beasts and global configurations may interfere with the security settings. And if you're using NGINX you don't have any out-of-the-box protection at all.

#### Are you safe?
First check if the database is exposed to the world by trying to download it with a browser: `https://yourserver.fqdn/app/db/db.sqlite`

If you can download the file, your data is publicly available which is a Bad Thing™.

#### Solutions

* Deny reading of app directory. You need to add rules to your web server configuration that denies a client to request files in the app directory.
* Move the database directory out of the webroot. Move the directory to a safe place and adjust `config.php` so MunkiReport uses the new location (e.g. `$conf['pdo_dsn'] = 'sqlite:/var/munkireport/db/db.sqlite';`). The correct place to put the database directory depends on your server.

### Troubleshooting

## MySQL

### Setup

MySQL version 5.7.7 or higher MariaDB 10.2.2 or higher is required for MunkiReport 2.7 and above. Installation instructions are available for [MySQL](https://dev.mysql.com/doc/refman/8.0/en/installing.html) and [MariaDB](https://mariadb.com/kb/en/library/getting-installing-and-upgrading-mariadb/). The database may be hosted on another server or locally installed.

To use MySQL, in MunkiReport v3.3 and above, edit the `.env` file and add the following configuration options for your database server. (_configuration examples for < v3.3 can be found in the `config_default.php` file_)

### Configuration

Available variables include the following:

```bash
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

Once you have installed MySQL, you will need to add the database named 'munkireport' to MySQL otherwise it won't be able to run the migrations.  To do this open a MySQL Command Line and type:
`create database munkireport;`

### Troubleshooting

If you are having migration errors, it is possible that your database version is below the recommendation. You also may have character set issues with the database itself, with some older versions of MunkiReport/MySQL defaulting to `utf8` or some other version that is not fully compatible.  To resolve this, open the MySQL Installer and run through the wizard.  When it asks for the authentication method, make sure to select 'Use Legacy Authentication Method'.

When connecting to a MariaDB on a Synology, you have to add the port inside `CONNECTION_HOST` variable:
```
CONNECTION_HOST="127.0.0.1:3307"
```