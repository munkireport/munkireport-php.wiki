Munkireport is built around modules. You should consider a module as a self contained unit that is responsible for collecting data, processing data and storing data in the database. Modules have an API to retrieve the collected data to and present it.

### Client side setup

By default munkireport will only install 3 basic reporting modules: `munkireport`, `managed installs` and `disk_report`. If you want the client to report on more items, visit:

`http://example.com/index.php?/install/dump_modules/config`

Paste the resulting `$conf['modules'] = array(...);` in your `config.php` file. Remove items that you don't need reporting on from the array (e.g. `servermetrics`, `certificate` and `service` only make sense when installed on a client that runs Mac OS X server).

Then you can create a package as described here https://github.com/munkireport/munkireport-php/wiki/Client-setup and distribute that to your clients.

**Note:** If you later decide to add/remove modules post client install, you will need to redistribute the resultant Munki Report package created for your clients through your preferred distribution method.

### Hide unused modules

By default, all modules are presented in the User Interface. If you want to hide the modules that you don't use on your clients, you can set the preference `hide_inactive_modules` to `true` in your `config.php` file.

```php
$conf['hide_inactive_modules'] = true;
```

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
| applications | [Applications Module](/munkireport/munkireport-php/tree/master/app/modules/applications) | Shows information about applications on the client. |
| appusage | [AppUsage Module](/munkireport/munkireport-php/tree/master/app/modules/appusage) | Requires [Munki 3](https://github.com/munki/munki/wiki/Munki-3-Information) or [crankd](https://github.com/nigelkersten/pymacadmin) to monitor application usage |
| ard | [ARD Module](/munkireport/munkireport-php/tree/master/app/modules/ard) | |
| bluetooth | [Bluetooth Module](/munkireport/munkireport-php/tree/master/app/modules/bluetooth) | Connected bluetooth devices and battery state |
| backup2go | [Backup2Go Module](/munkireport/munkireport-php/tree/master/app/modules/backup2go) | |
| caching | [Caching Module](/munkireport/munkireport-php/tree/master/app/modules/caching) | OS X Server specific caching stats |
| certificate | [Certificate Module](/munkireport/munkireport-php/tree/master/app/modules/certificate) | OS X Server specific |
| crashplan | [Crashplan Module](/munkireport/munkireport-php/tree/master/app/modules/crashplan) | |
| deploystudio | [DeployStudio Module](/munkireport/munkireport-php/tree/master/app/modules/deploystudio) | |
| detectx | [DetectX Module](/munkireport/munkireport-php/tree/master/app/modules/detectx) | Pulls data from DetectX results json. It does not run DetectX, admins are responsible for creating their own launch daemon that runs DetectX and provides the results data. |
| devtools | [DevTools Module](/munkireport/munkireport-php/tree/master/app/modules/devtools) | Details information about the development tools on the Mac. |
| directory_service | [Directory Service Module](/munkireport/munkireport-php/tree/master/app/modules/directory_service) | Directory service binding type and status |
| disk_report | [Disk Report Module](/munkireport/munkireport-php/tree/master/app/modules/disk_report) | Connected drive type, size, and OS SMART status |
| displays_info | [Displays Information Module](/munkireport/munkireport-php/tree/master/app/modules/displays_info) | Connected display info |
| event | [Events Module](/munkireport/munkireport-php/tree/master/app/modules/event) | Dashboard widget showing client messages |
| fan_temps | [FanTemps Module](/munkireport/munkireport-php/tree/master/app/modules/fan_temps) | Fan speeds and thermal sensor temperatures |
| filevault_escrow | [FileVault 2 Escrow Module](/munkireport/munkireport-php/tree/master/app/modules/filevault_escrow) | |
| filevault_status | [FileVault Status Module](/munkireport/munkireport-php/tree/master/app/modules/filevault_status) | |
| findmymac | [Find My Mac Module](/munkireport/munkireport-php/tree/master/app/modules/findmymac) | |
| firmware_escrow | [FirmwareEscrow Module](/munkireport/munkireport-php/tree/master/app/modules/firmware_escrow) | |
| fonts | [Fonts Module](/munkireport/munkireport-php/tree/master/app/modules/fonts) | |
| gpu | [GPU Module](/munkireport/munkireport-php/tree/master/app/modules/gpu) | Video card information |
| gsx | [GSX Module](/munkireport/munkireport-php/tree/master/app/modules/gsx) | Requires [GSX account](http://www.apple.com/support/programs/ssa/) with Apple. See "GSX lookups" section in config.php for more configuration details.|
| homebrew | [Homebrew Module](/munkireport/munkireport-php/tree/master/app/modules/homebrew) | |
| homebrew_info | [Homebrew Info Module](/munkireport/munkireport-php/tree/master/app/modules/homebrew_info) | |
| installhistory | [Installhistory Module](/munkireport/munkireport-php/tree/master/app/modules/installhistory) | Apple and 3rd party install history |
| inventory | [Inventory Module](/munkireport/munkireport-php/tree/master/app/modules/inventory) | |
| localadmin | [Localadmin Module](/munkireport/munkireport-php/tree/master/app/modules/localadmin) | Lists local admins configured on the client |
| location | [Location Module](/munkireport/munkireport-php/tree/master/app/modules/location) | Requires external [pinpoint](https://github.com/clburlison/pinpoint/) project |
| managedinstalls | [ManagedInstalls Module](/munkireport/munkireport-php/tree/master/app/modules/managedinstalls) | munki managed installs info |
| mbbr_status | [Malwarebytes Module](/munkireport/munkireport-php/tree/master/app/modules/mbbr_status/) | Provides activation information for clients using Malwarebytes Breach Remediation's CLI tool, MBBR. |
| munki_facts | [Munki Facts Module](/munkireport/munkireport-php/tree/master/app/modules/munki_facts) | Provides the results of munki conditions, allowing admins to easily generate their own reportable datapoints without creating custom MunkiReport modules. |
| munkiinfo | [Munkiinfo Module](/munkireport/munkireport-php/tree/master/app/modules/munkiinfo) | munki client configuration info |
| munkireport | [Munkireport Module](/munkireport/munkireport-php/tree/master/app/modules/munkireport) | |
| munkireportinfo | [MunkiReport Info Module](/munkireport/munkireport-php/tree/master/app/modules/munkireportinfo) | |
| network | [Network Module](/munkireport/munkireport-php/tree/master/app/modules/network) | |
| network_share | [Network Shares Module](/munkireport/munkireport-php/tree/master/app/modules/network_shares) | |
| power | [Power Module](/munkireport/munkireport-php/tree/master/app/modules/power) | |
| printer | [Printer Module](/munkireport/munkireport-php/tree/master/app/modules/printer) | |
| profile | [Profile Module](/munkireport/munkireport-php/tree/master/app/modules/profile) | |
| sccm_status | [SCCM Status Module](/munkireport/munkireport-php/tree/master/app/modules/sccm_status) | |
| security | [Security Module](/munkireport/munkireport-php/tree/master/app/modules/security) | |
| servermetrics | [Servermetrics Module](/munkireport/munkireport-php/tree/master/app/modules/servermetrics) | OS X Server specific |
| service | [Service Module](/munkireport/munkireport-php/tree/master/app/modules/service) | OS X Server specific |
| smart_stats | [SMART Stats Module](/munkireport/munkireport-php/tree/master/app/modules/smart_stats) | Requires 3rd party [smartmontools](https://www.smartmontools.org) |
| softwareupdate | [SoftwareUpdate Module](/munkireport/munkireport-php/tree/master/app/modules/softwareupdate) | |
| timemachine | [Timemachine Module](/munkireport/munkireport-php/tree/master/app/modules/timemachine) | |
| usage_stats | [Usage Stats Module](/munkireport/munkireport-php/tree/master/app/modules/usage_stats) | Presents information about network, disk, CPU, and GPU activity. This module is only supported on 10.10 and higher. |
| usb | [USB Module](/munkireport/munkireport-php/tree/master/app/modules/usb) | |
| user_sessions | [User Sessions Module](/munkireport/munkireport-php/tree/master/app/modules/user_sessions/) | Gathers logins, logout, shut downs, and reboots on the client computer. |
| warranty | [Warranty Module](/munkireport/munkireport-php/tree/master/app/modules/warranty) | |
| wifi | [Wifi Module](/munkireport/munkireport-php/tree/master/app/modules/wifi) | 