To ease developing features for Munkireport, it is advised to set up a local development environment where you can test your code or the code written by others. The easiest way to do that is to run MunkiReport on your own Mac using `git` and the built-in `PHP` webserver.

## Composer Settings

Starting with version 3, a composer file was created to manage the dependencies of the project. With 3.3, the modules are now a part of the dependencies which makes managing the composer file more important.

`composer.json` should now be considered the default values of the project and any alterations should begin to be placed in `composer.local.json`. 

### `composer.local.json` example:

```json
{
    "require": {
        "adldap2/adldap2": "^8.0"
    }
}
```

To create this file and load into project, simply run the following command:

```sh
COMPOSER=composer.local.json composer require adldap2/adldap2:^8.0
composer dumpautoload --no-dev
```
