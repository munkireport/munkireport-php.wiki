Starting with MunkiReport version 3, migrations need to be written separately from the model.

The easiest way to add a migration is to use the commandline tool `build/addmigration` that is supplied with MunkiReport.

## Examples

To add a migration for an existing built-in module:
```sh
build/addmigration app/modules/ard add_a_fifth_textfield
```

To add a migration to a custom module:
```sh
build/addmigration path/to/custom/module add_a_fifth_textfield
```

To add an initial migration to a custom module:
```sh
build/addmigration path/to/custom/module
```

## Filename

The migration filename needs to follow this convention: `yyyy_mm_dd_hhmmss_module_fix_indexes.php`

## Classname

The Classname of the migration needs to match the classname at the end of the filename and has to be CamelCased:

```php
class ModuleFixIndexes extends Migration
```
## More information

https://laravel.com/docs/5.0/schema


