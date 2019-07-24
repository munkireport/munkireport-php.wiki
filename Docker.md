Whether you want to test MunkiReport or run it in a production environment [Docker](https://www.docker.com/what-docker) might be the easiest way to do that. The official Docker image for MunkiReport is available on Docker Hub: [munkireport/munkireport-php](https://hub.docker.com/r/munkireport/munkireport-php/)

Since you will want the data to persist between docker runs, the database will need to reside outside of the MunkiReport Docker container. The directions below provide a few ways to accomplish that:

## Basic Setup
First create a persistent volume for the database. The command below creates a docker volume that binds to a directory on the host machine:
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
You should now be able to open a browser and access MunkiReport on port 80 of your host machine.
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
```docker run -d --name="munkireport" \
  -e "SITENAME=I ❤️ MunkiReport" \
  -e "MODULES=applications, ard, bluetooth, certificate, disk_report, displays_info, extensions, filevault_status, fonts, ibridge, installhistory, inventory, localadmin, managedinstalls, munkireport, network, power, printer, profile, security, usb, user_sessions, warranty" \
  -v munkireport-db:/var/munkireport/app/db \
  -p 80:80 \
  munkireport/munkireport-php:release-latest```

See also [MunkiReport Configuration Variables](https://github.com/munkireport/munkireport-php/wiki/Server-Configuration)

Additionally, you can use `--env-file` flag to reference a file containing a list of environmental variables. This can be useful to reduce the length of the `docker run` command. An example [.env](https://github.com/munkireport/munkireport-php/blob/master/.env.example) file is provided in the main munkireport-php repo. Please note that when using `--env-file` you should not use quotes around the values as the quotes get passed to the container due to a bug in docker. To fix this in the provided example file, run the following command:
```
/usr/bin/sed 's/\"//g' .env.example > .env
```