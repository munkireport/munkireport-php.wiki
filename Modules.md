Munkireport is built around modules. You should consider a module as a self contained unit that is responsible for collecting data, processing data and storing data in the database. Modules have an API to retrieve the collected data to and present it.

### Client side setup

By default munkireport will only install 3 basic reporting modules: `munkireport`, `managed installs` and `disk_report`. If you want the client to report on more items, visit:

`http://example.com/index.php?/install/dump_modules/config`

Paste the resulting `$conf['modules'] = array(...);` in your `config.php` file. Remove items that you don't need reporting on from the array (e.g. `servermetrics`, `certificate` and `service` only make sense when installed on a client that runs Mac OS X server).

Then you can create a package as described here https://github.com/munkireport/munkireport-php/wiki/Client-setup and distribute that to your clients.

**Note:** If you later decide to add/remove modules post client install, you will need to redistribute the resultant Munki Report package created for your clients through your preferred distribution method.

### Default modules

There are a couple of modules that are always used:

| Module name | Description |
| ----------- | ----------- |
| machine | collects basic facts about the machine that don't change often |
| report data | collects basic facts about the machine that do change often |
| tag | module to add tags to a machine in the GUI |
| comment | module to add comments to a machine in the GUI |

### Module descriptions

| Module name | Description | Comment |
| ----------- | ----------- | ------- |
| ard | [ARD Module](/munkireport/munkireport-php/tree/master/app/modules/ard) | |
| bluetooth | [Bluetooth module](/munkireport/munkireport-php/tree/master/app/modules/bluetooth) | |
| certificate | [Certificate Module](/munkireport/munkireport-php/tree/master/app/modules/certificate) | OS X Server specific |
| crashplan | [Crashplan Module](/munkireport/munkireport-php/tree/master/app/modules/crashplan) | |
| directory_service | [Directory Service module](/munkireport/munkireport-php/tree/master/app/modules/directory_service) | |
| disk_report | [Disk Report module](/munkireport/munkireport-php/tree/master/app/modules/disk_report) | |
| displays_info | [Displays Information module](/munkireport/munkireport-php/tree/master/app/modules/displays_info) | |
| messages | [Displays Events Module](/munkireport/munkireport-php/tree/master/app/modules/event) | |
| filevault_escrow | [FileVault 2 Escrow module](/munkireport/munkireport-php/tree/master/app/modules/filevault_escrow) | |
| filevault_status | [FileVault Status module](/munkireport/munkireport-php/tree/master/app/modules/filevault_status) | |
| findmymac | [Find My Mac module](/munkireport/munkireport-php/tree/master/app/modules/findmymac) | |
| gsx | [GSX module](/munkireport/munkireport-php/tree/master/app/modules/gsx) | Requires [GSX account](http://www.apple.com/support/programs/ssa/) with Apple. See "GSX lookups" section in config.php for more configuration details.|
| installhistory | [Installhistory Module](/munkireport/munkireport-php/tree/master/app/modules/installhistory) | |
| inventory | [Inventory Module](/munkireport/munkireport-php/tree/master/app/modules/inventory) | |
| localadmin | [Localadmin Module](/munkireport/munkireport-php/tree/master/app/modules/localadmin) | |
| location | [Location Module](/munkireport/munkireport-php/tree/master/app/modules/location) | Requires external [pinpoint](https://github.com/clburlison/pinpoint/) project |
| managedinstalls | [Managedinstalls module](/munkireport/munkireport-php/tree/master/app/modules/managedinstalls) | |
| munkiinfo | [Munkiinfo module](/munkireport/munkireport-php/tree/master/app/modules/munkiinfo) | |
| munkireport | [Munkireport module](/munkireport/munkireport-php/tree/master/app/modules/munkireport) | |
| network | [Network module](/munkireport/munkireport-php/tree/master/app/modules/network) | |
| power | [Power module](/munkireport/munkireport-php/tree/master/app/modules/power) | |
| printer | [Printer module](/munkireport/munkireport-php/tree/master/app/modules/printer) | |
| profile | [Profile module](/munkireport/munkireport-php/tree/master/app/modules/profile) | |
| security | [Security module](/munkireport/munkireport-php/tree/master/app/modules/security) | |
| servermetrics | [Servermetrics module](/munkireport/munkireport-php/tree/master/app/modules/servermetrics) | OS X Server specific |
| service | [Service module](/munkireport/munkireport-php/tree/master/app/modules/service) | OS X Server specific |
| timemachine | [Timemachine Module](/munkireport/munkireport-php/tree/master/app/modules/timemachine) | |
| warranty | [Warranty module](/munkireport/munkireport-php/tree/master/app/modules/warranty) | |
| wifi | [Wifi module](/munkireport/munkireport-php/tree/master/app/modules/wifi) | 