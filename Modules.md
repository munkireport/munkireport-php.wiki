Munkireport is built around modules. You should consider a module as a self contained unit that is responsible for collecting data, processing data and storing data in the database. Modules have an API to retrieve the collected data to and present it.


### Default modules

There are a couple of modules that are always used:

| Module name | Description |
| ----------- | ----------- |
| machine | collects basic facts about the machine that don't change often |
| report data | collects basic facts about the machine that do change often |
| tag | module to add tags to a machine in the GUI |
| comment | module to add comments to a machine in the GUI |

### Module descriptions

By default munkireport will only install 2 basic reporting modules: `munkireport` and `disk_report`. If you want the client to report on more items, visit:

`http://example.com/index.php?/install/dump_modules/config`

Paste the resulting `$conf['modules'] = array(...);` in your `config.php` file. Remove items that you don't need reporting on from the array (e.g. `servermetrics`, `certificate` and `service` only make sense when installed on a client that runs Mac OS X server).

| Module name | Description |
| ----------- | ----------- |
| ard | [ARD Module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/ard) |
| bluetooth | [Bluetooth module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/bluetooth) |
| certificate* | [Certificate Module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/certificate) |
| crashplan | [Crashplan Module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/crashplan) |
| directory_service | [Directory Service module](https://github.com/munkireport/munkireport-php/blob/master/app/modules/directory_service) |
| disk_report | [Disk Report module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/disk_report) |
| displays_info | [Displays Information module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/displays_info) |
| messages | [Displays Events Module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/event)
| filevault_escrow | [FileVault 2 Escrow module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/filevault_escrow) |
| filevault_status | [FileVault Status module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/filevault_status) |
| installhistory | [Installhistory Module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/installhistory) |
| inventory | [Inventory Module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/inventory) |
| localadmin | [Localadmin Module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/localadmin) |
| munkireport | [Munkireport module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/munkireport) |
| network | [Network module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/network) |
| power | [Power module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/power) |
| printer | [Printer module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/printer)
| profile | [Profile module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/profile) |
| servermetrics* | [Servermetrics module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/servermetrics) |
| service* | [Service module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/service) |
| timemachine | [Timemachine Module](https://github.com/munkireport/munkireport-php/tree/wip/app/modules/timemachine) |
| warranty | [Warranty module](https://github.com/munkireport/munkireport-php/tree/master/app/modules/warranty) |

_*) OS X Server specific module_