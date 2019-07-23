If you would like to test MunkiReport, [Docker](https://www.docker.com/what-docker) might be the easiest way to do that. The official Docker image for MunkiReport is available here:

* [munkireport/munkireport-php](https://hub.docker.com/r/munkireport/munkireport-php/)

***

Beyond testing, Docker is also a great way to run MunkiReport in a production environment. Since you will want the data to persist between docker runs, the database will need to reside outside of the MunkiReport Docker container. The directions below provide a few ways to accomplish that:

## Run instructions
First create a persistent volume for the database. The command below creates a docker volume that binds to a directory on the host computer:

```
docker volume create --name munkireport-db
```

Start the MR-PHP container as follows, referencing the volume created in the previous step:

```
docker run -d --name="munkireport" \
  -v munkireport-db:/var/munkireport/app/db \
  -p 80:80 \
  munkireport/munkireport-php:release-latest
```

### Settings
Most variables are exposed for configuration via environment:

-`SITENAME:` The name of your site, displayed in the title.
-`MODULES:` A comma delimited list of enabled modules.
-`AUTH_METHODS:` A comma delimited list of authentication methods.

See also [MunkiReport Configuration variables](https://github.com/munkireport/munkireport-php/wiki/Server-Configuration)
When running MunkiReport in docker, you can start the container with the proper env vars by using the `-e` flag or use `--env-file`. Please note that when using `--env-file` that you should not use quotes around the values as they get passed to the container.

Example:

```
docker run -d --name="munkireport" \
  -e "SITENAME=I ❤️ MunkiReport" \
  -e "MODULES=applications, ard, bluetooth, certificate, disk_report, displays_info, extensions, filevault_status, fonts, ibridge, installhistory, inventory, localadmin, managedinstalls, munkireport, network, power, printer, profile, security, usb, user_sessions, warranty" \
  -v munkireport-db:/var/munkireport/app/db \
  -p 80:80 \
  munkireport/munkireport-php:release-latest
```