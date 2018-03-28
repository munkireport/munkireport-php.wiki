How to install munkireport on High Sierra Server (V5.5) in a subdirectory of the default website.

If you are running an older version of macOS server, you may need to upgrade php, see [[Upgrading PHP for Server.app]]

_Replace FQDN with the actual hostname of your server_

## Download and setup macOS Server

* Install macOS server from the appstore
* Click on Websites
* Enable Websites
* Check the php checkbox (Server 5.5 comes with PHP 7.1)

Now check if the server is running ok:
* Visit https://FQDN

## Download MunkiReport and move source files

* Download MunkiReport from https://github.com/munkireport/munkireport-php/releases/download/v3.1.1/munkireport-3.1.1.zip
* Unzip MunkiReport
* Move the resulting munkireport-3 directory to `/Users/Shared`

## Setup MunkiReport

Run some terminal commands to setup MunkiReport

### Fix permissions
Make sure the MunkiReport sourcefiles are readable for the webserver.
```
sudo chmod a+rx /Users/Shared/munkireport-3
```

### Create symlink
The sourcefiles are not in the webdirectory of the server for security reasons. We only need to symlink the `public` directory of MunkiReport to the webdirectory.
```
sudo ln -s /Users/Shared/munkireport-3/public /Library/Server/Web/Data/Sites/Default/munkireport
```
### Initialize the database
You need to initialize the database in three steps:

1. Create db file
```
touch app/db/db.sqlite
```
2. Run migrations
```
php database/migrate.php
```

3. Change ownership of the sqlite db to `_www`
```
sudo chown -R _www app/db
```


## Create empty config file

```
echo "<?php" > config.php
```

## Create the first User
Visit https://FQDN/munkireport and follow the instructions.