Whether you want to test MunkiReport or run it in a production environment [Docker](https://www.docker.com/what-docker) might be the easiest way to do that. The official Docker image for MunkiReport is available on Docker Hub: [munkireport/munkireport-php](https://hub.docker.com/r/munkireport/munkireport-php/)

Since you will want the data to persist between docker runs, the database will need to reside outside of the MunkiReport Docker container. The directions below provide a way to accomplish that.

## Basic Setup
First create a persistent volume for the database. The command below creates a docker volume that binds to a directory on the host machine. This only has to be done once on the host:
```
docker volume create --name munkireport-db
```
Start the MunkReport container as follows, referencing the volume created in the previous step:
```
docker run -d --name="munkireport" \
  -v munkireport-db:/var/munkireport/app/db \
  -p 80:80 \
  munkireport/munkireport-php:release-latest
```
This basic setup with use a SQLite database that is perfect for testing. You should now be able to open a browser and access MunkiReport on port 80 of your host machine.

You can also inspect the docker volume that contains the database by running the following command:
```
docker volume inspect munkireport-db
```
Which should output something similar to the following:
```# docker volume inspect munkireport-db
[
    {
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/munkireport-db/_data",
        "Name": "munkireport-db",
        "Options": {},
        "Scope": "local"
    }
]
```
Your database data will be contained in the directory listed by `"Mountpoint":`

## Configuring MunkiReport Settings
MunkiReport is configured using environmental variables. Below are a few examples to start out with:

*`SITENAME:` The name of your site, displayed in the title.
*`MODULES:` A comma delimited list of enabled modules.
*`AUTH_METHODS:` A comma delimited list of authentication methods.

When running MunkiReport in docker, you can start the container with the environmental variables by using the `-e` flag, like in the example below:
```
docker run -d --name="munkireport" \
  -e "SITENAME=I ❤️ MunkiReport" \
  -e "MODULES=applications, ard, bluetooth, certificate, disk_report, displays_info, extensions, filevault_status, fonts, ibridge, installhistory, inventory, localadmin, managedinstalls, munkireport, network, power, printer, profile, security, usb, user_sessions, warranty" \
  -v munkireport-db:/var/munkireport/app/db \
  -p 80:80 \
  munkireport/munkireport-php:release-latest
```

See also [MunkiReport Configuration Variables](https://github.com/munkireport/munkireport-php/wiki/Server-Configuration)

Additionally, you can use `--env-file` flag to reference a file containing a list of environmental variables. This can be useful to reduce the length of the `docker run` command. An example [.env](https://github.com/munkireport/munkireport-php/blob/master/.env.example) file is provided in the main munkireport-php repo. Please note that when using `--env-file` you should not use quotes around the values as the quotes get passed to the container due to a bug in docker. To fix this in the provided example file, run the following command:
```
/usr/bin/sed 's/\"//g' .env.example > .env
```
## Additional Setup Examples
MunkiReport can also be used with an external MySQL database, but that can also be run in docker! Below is a example of the docker run commands to use a MySQL database container:

As in the previous example, we will start by creating a persistent volume for the database. This only has to be done once on the host:
```
docker volume create --name munkireport-db
```
Next start the MySQL container using the command below. You need to specify version 5 of MySQL due to a [change](https://dev.mysql.com/doc/refman/8.0/en/upgrading-from-previous-series.html#upgrade-caching-sha2-password) in the default authentication plugin that breaks functionality we need:
```
docker run -d \
  --name="munkireport-mysql" \
  -v=munkireport-db:/var/lib/mysql \
  -p 3306:3306 \
  -e "MYSQL_ROOT_PASSWORD=root" \
  -e "MYSQL_DATABASE=munkireport" \
  -e "MYSQL_USER=admin" \
  -e "MYSQL_PASSWORD=admin" \
  mysql:5
```
Next start the MunkReport container as follows, referencing the volume created in the previous step, and passing the environmental variables to use the MySQL database instead of the default SQLite database:
```
docker run -d --name="munkireport" \
  -v munkireport-db:/var/munkireport/app/db \
  -p 80:80 \
  -e "CONNECTION_DRIVER=mysql" \
  -e "CONNECTION_HOST=HOST_IP_HERE" \
  -e "CONNECTION_PORT=3306" \
  -e "CONNECTION_DATABASE=munkireport" \
  -e "CONNECTION_USERNAME=admin" \
  -e "CONNECTION_PASSWORD=admin" \
  munkireport/munkireport-php:release-latest
```
MunkiReport will now be using MySQL which is also running in a docker container, however MySQL will be storing the database on the host using the docker volume "munkireport-db", so the data will persist.