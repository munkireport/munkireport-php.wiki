## Where's the data?

Data is stored in a database. Munkireport is database agnostic, which means that you could store the data in a variety of database engines (MySQL or Sqlite). The database consists of tables, each with their own set of data.
All tables in Munkireport are created using a model. Models live either in /app/models or are available as /module/module_name/module_name_model.php If you inspect the model file, you can figure out what the name of the table is, and which columns are available.

## Combining tables

Sometimes you need information that is stored in different tables. You can use JOIN to concatenate information from different tables.

## SQLite

### Setup

By default, MunkiReport installs with SQLite enabled. The database is stored in `app/db/db.sqlite`

### Configuration

Available variables include the following:

```sh
CONNECTION_DRIVER="sqlite"
CONNECTION_DATABASE="db/db.sqlite"
```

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

### Configuration

### Troubleshooting