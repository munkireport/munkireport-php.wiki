When using Docker, adding custom modules is done slightly differently. This guide will assume you followed the [demo setup](https://github.com/munkireport/munkireport-php/wiki/Docker), so if you changed anything from that guide, you'll need to make some modifications here.

First, you'll want to find the module you want to add. See [this list](https://github.com/munkireport/munkireport-php/wiki/Modules#unofficialbeta-modules) elsewhere on the wiki for examples of modules you can install.

Next, you'll want to visit that module's "releases" page and download the zip file for the latest version. Unzip it, and copy the entire folder to `/data/docker/munkireport/local/modules` (create the `modules` directory if it doesn't already exist). If there's a version number at the end, rename it to just the module's name. For example, change `bees-1.0` to just `bees`.

In your `munkireport.env` file, add the name of the module to the `MODULES` list. Save the file.

Run `/data/scripts/update_docker_containers.sh` to rebuild the container (since you changed the env file). This will enable the module that you uploaded.

Once your MunkiReport container has been recreated, you'll need to run the migrations for the module to create the database tables specific to this module. Click Admin > Upgrade Database, then click the Update button.

Finally, you'll probably need to create a new client package (since the module you installed probably contains a client script). You can find instructions on how to do that [here](https://github.com/munkireport/munkireport-php/wiki/Client-setup). Be sure to specify a higher version than the one you're already deploying, so Munki installs it on your fleet!