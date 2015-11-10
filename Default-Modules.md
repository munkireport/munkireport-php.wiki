Default Modules
===============

By default munkireport will only install 2 basic reporting modules: `machine` and `reportdata`. If you want the client to report on more items, visit:

`http://example.com/index.php?/install/dump_modules/config`

Paste the resulting `$conf['modules'] = array(...);` in your `config.php` file. Remove items that you don't need reporting on from the array (e.g. `servermetrics`, `certificate` and `service` only make sense when installed on a client that runs Mac OS X server).

### Module descriptions

| Module name | Description |
| ----------- | ----------- |
| ard | Remote Management Computer Information found in System Preferences > Sharing > Remote Management > Computer Settings... |
| bluetooth | [Bluetooth module](https://github.com/munkireport/munkireport-php/blob/master/app/modules/bluetooth) |
| certificate* | _Add description / link_ |
| comment | _Add description / link_ |
| directory_service | [Directory Service module](https://github.com/munkireport/munkireport-php/blob/master/app/modules/directory_service) |
| disk_report | [Disk Report module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/disk_report) |
| displays_info | [Displays Information module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/displays_info) |
| filevault_escrow | [FileVault 2 Escrow module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/filevault_escrow) |
| filevault_status | Reports FileVault status and enabled users |
| installhistory | _Add description / link_ |
| inventory | _Add description / link_ |
| localadmin | Reports local administrator accounts |
| machine | _Add description / link_ |
| munkireport | _Add description / link_ |
| network | [Network module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/network) |
| power | [Power module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/power) |
| profile | [Profile module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/profile) |
| reportdata | _Add description / link_ |
| servermetrics* | _Add description / link_ |
| service* | _Add description / link_ |
| tag | _Add description / link_ |
| timemachine | _Add description / link_ |
| warranty | [Warranty module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/warranty) |

_*) OS X Server specific module_
