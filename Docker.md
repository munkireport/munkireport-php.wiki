If you would like to test MunkiReport, [Docker](https://www.docker.com/what-docker) might be the easiest way to do that. The official Docker image for MunkiReport is available here:

* [munkireport/munkireport-php](https://hub.docker.com/r/munkireport/munkireport-php/)

***

**Note about Docker:** Start the container with the proper env vars by using the `-e` flag or use `--env-file`. Please note that when using `--env-file` that you should not use quotes around the values as they get passed to the container.