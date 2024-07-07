You can run a quick demo on your local machine to see what MunkiReport is all about. The only thing you need is a macOS machine, a terminal (Terminal.app) and a web browser.
The demo uses the built-in web server of php, which is not very secure or robust but will suffice for the purpose of a quick demonstration and for development purposes.

## Get MunkiReport

- Download the v6 (beta) from the github site
- Or, if you are brave download the latest WIP from Mosen's Github https://github.com/mosen/munkireport-php/tree/wip

## Get PHP

- If you are using macOS 12 or higher then you need to install and sign your own PHP
- a recipe for doing so is here: https://github.com/precursorca/php-recipe

## Jump into the Terminal

- Open Terminal.app
- In the terminal, step into the downloaded (and unzipped) MunkiReport directory: 
```shell
cd ~/Downloads/munkireport-php-v6

## Install the dependencies

```
- If you don't have composer installed on your mac run (Note: This script can be found in the Main repository and not the WIP one.)
```shell
./build/setup_composer.sh
```

- Using composer, you can install all dependencies:
```
composer install
```

## Set up configuration

- Now you can start with the default settings which are stored in a file named `.env`
```shell
cp .env.example .env
```

## Set up the database

- To set up the database, edit `.env` so that `DB_CONNECTION=sqlite` is uncommented.
- MunkiReport needs the database file to exist so run:
```shell
touch app/db/db.sqlite
```
- With the database file in place, we can run migrations which will set up all necessary tables:
```
./please migrate
```

## Create the first user

- MunkiReport needs a user account, so we create one:
```
./please user:create
```

You may have to add that user to the .env file changing:
```
ROLES_ADMIN="admin@localhost"
```
to:
```
ROLES_ADMIN="youradmin@example.com"
```

## Run the server

- Start the internal development server:
```shell
php -S 127.0.0.1:8888 -t public
```
You're done! If you don't see any errors, you should be able to visit your demo MunkiReport instance by visiting http://127.0.0.1:8080 in your browser. You can login with the user account you just created.

## Python3

munkireport v.6 requires Python 3. The recommended version 3.10 of Mac Admins Python can be found on this page: https://github.com/macadmins/python/releases/tag/v3.10.11.80742

## API

API is still available and instructions for version 6 are on the Wiki API page.

## Configure the client

We're going to use your machine as client, type

```sh
sudo /bin/bash -c "$(curl -s 'http://localhost:8888/index.php?/install')"
```

This will install and configure MunkiReport on your local machine. Now run:

```sh
sudo /usr/local/munkireport/munkireport-runner
```

to populate your MunkiReport server with client data

## Stop the server

If you want to stop the server, type Ctrl-C to quit

## Uninstall MunkiReport

To uninstall MunkiReport just remove the installed files:

```sh
sudo rm -r /usr/local/munkireport/
sudo rm /usr/local/munki/postflight
sudo rm /usr/local/munki/report_broken_client
sudo rm /Library/Preferences/MunkiReport.plist
sudo rm -r /Library/MunkiReport
sudo rm /Library/LaunchDaemons/com.github.munkireport.runner.plist
sudo pkgutil --forget com.github.munkireport
```