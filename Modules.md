MunkiReport is built around modules. You should consider a module as a self contained unit that is responsible for collecting data, processing data and storing data in the database. Modules have an API to retrieve the collected data to and present it.

### Client side setup

MunkiReport includes 3 example reporting modules: `munkireport`, `managed installs` and `disk_report`. _If you add other modules and wish to continue using these modules, you will need to include them in your `.env` file as well._

If you want the client to report on more items, visit:

`http://example.com/index.php?/install/dump_modules/env`

Paste the resulting `MODULES="..."` in your `.env` file. Remove items that you don't need reporting on from the array (e.g. `servermetrics`, `certificate` and `service` only make sense when installed on a client that runs Mac OS X server).

Then you can create a package as described here https://github.com/munkireport/munkireport-php/wiki/Client-setup and distribute that to your clients.

**Note:** If you later decide to add/remove modules post client install, you will need to redistribute the resultant Munki Report package created for your clients through your preferred distribution method.

### Hide unused modules

By default, all modules are presented in the User Interface. If you want to hide the modules that you don't use on your clients, you can set the preference `hide_inactive_modules` to `true` in your `config.php` file.

```php
$conf['hide_inactive_modules'] = true;
```

### Default modules

There are a few modules that are always installed regardless of the `MODULES` setting:

| Module name | Description |
| ----------- | ----------- |
| machine | collects basic facts about the machine that don't change often |
| report data | collects basic facts about the machine that do change often |
| event | Dashboard widget showing client messages |
| tag | module to add tags to a machine in the GUI |
| comment | module to add comments to a machine in the GUI |

### Module descriptions

| Module name | Description | Comment |
| ----------- | ----------- | ------- |
| applications | [Applications Module](/munkireport/applications) | Shows information about applications on the client. |
| appusage | [AppUsage Module](/munkireport/appusage) | Requires [Munki 3](https://github.com/munki/munki/wiki/Munki-3-Information) or [crankd](https://github.com/nigelkersten/pymacadmin) to monitor application usage |
| ard | [ARD Module](/munkireport/ard) | |
| bluetooth | [Bluetooth Module](/munkireport/bluetooth) | Connected Bluetooth devices and battery state |
| backup2go | [Backup2Go Module](/munkireport/backup2go) | |
| caching | [Caching Module](/munkireport/caching) | |
| certificate | [Certificate Module](/munkireport/certificate) | OS X Server specific |
| crashplan | [Crashplan Module](/munkireport/crashplan) | |
| deploystudio | [DeployStudio Module](/munkireport/deploystudio) | |
| detectx | [DetectX Module](/munkireport/detectx) | Pulls data from DetectX results json. It does not run DetectX, admins are responsible for creating their own launch daemon that runs DetectX and provides the results data. |
| devtools | [DevTools Module](/munkireport/devtools) | Details information about the development tools on the Mac. |
| directory_service | [Directory Service Module](/munkireport/directory_service) | Directory service binding type and status |
| disk_report | [Disk Report Module](/munkireport/disk_report) | Connected drive type, size, and OS SMART status |
| displays_info | [Displays Information Module](/munkireport/displays_info) | Connected display info |
| event | [Events Module](/munkireport/event) | Dashboard widget showing client messages |
| fan_temps | [FanTemps Module](/munkireport/fan_temps) | Fan speeds and thermal sensor temperatures |
| filevault_escrow | [FileVault 2 Escrow Module](/munkireport/filevault_escrow) | |
| filevault_status | [FileVault Status Module](/munkireport/filevault_status) | |
| findmymac | [Find My Mac Module](/munkireport/findmymac) | |
| firmware_escrow | [FirmwareEscrow Module](/munkireport/firmware_escrow) | |
| fonts | [Fonts Module](/munkireport/fonts) | |
| gpu | [GPU Module](/munkireport/gpu) | Video card information |
| gsx | [GSX Module](/munkireport/gsx) | Requires [GSX account](http://www.apple.com/support/programs/ssa/) with Apple. See "GSX lookups" section in config.php for more configuration details.|
| homebrew | [Homebrew Module](/munkireport/homebrew) | |
| homebrew_info | [Homebrew Info Module](/munkireport/homebrew_info) | |
| installhistory | [Installhistory Module](/munkireport/installhistory) | Apple and 3rd party install history |
| inventory | [Inventory Module](/munkireport/inventory) | |
| localadmin | [Localadmin Module](/munkireport/localadmin) | Lists local admins configured on the client |
| location | [Location Module](/munkireport/location) | Requires external [pinpoint](https://github.com/jelockwood/pinpoint) project |
| managedinstalls | [ManagedInstalls Module](/munkireport/managedinstalls) | munki managed installs info |
| mbbr_status | [Malwarebytes Module](/munkireport/mbbr_status/) | Provides activation information for clients using Malwarebytes Breach Remediation's CLI tool, MBBR. |
| munki_facts | [Munki Facts Module](/munkireport/munki_facts) | Provides the results of munki conditions, allowing admins to easily generate their own reportable datapoints without creating custom MunkiReport modules. |
| munkiinfo | [Munkiinfo Module](/munkireport/munkiinfo) | munki client configuration info |
| munkireport | [Munkireport Module](/munkireport/munkireport) | |
| munkireportinfo | [MunkiReport Info Module](/munkireport/munkireportinfo) | |
| network | [Network Module](/munkireport/network) | |
| network_share | [Network Shares Module](/munkireport/network_shares) | |
| power | [Power Module](/munkireport/power) | |
| printer | [Printer Module](/munkireport/printer) | |
| profile | [Profile Module](/munkireport/profile) | |
| sccm_status | [SCCM Status Module](/munkireport/sccm_status) | |
| security | [Security Module](/munkireport/security) | |
| servermetrics | [Servermetrics Module](/munkireport/servermetrics) | OS X Server specific |
| service | [Service Module](/munkireport/service) | OS X Server specific |
| smart_stats | [SMART Stats Module](/munkireport/smart_stats) | Requires 3rd party [smartmontools](https://www.smartmontools.org) |
| softwareupdate | [SoftwareUpdate Module](/munkireport/softwareupdate) | |
| timemachine | [Timemachine Module](/munkireport/timemachine) | |
| usage_stats | [Usage Stats Module](/munkireport/usage_stats) | Presents information about network, disk, CPU, and GPU activity. This module is only supported on 10.10 and higher. |
| usb | [USB Module](/munkireport/usb) | |
| user_sessions | [User Sessions Module](/munkireport/user_sessions/) | Gathers logins, logout, shut downs, and reboots on the client computer. |
| warranty | [Warranty Module](/munkireport/warranty) | |
| wifi | [Wifi Module](/munkireport/wifi) | 

### Module installation overview:

A module creator can now create modules in a dedicated repo. To make them available with composer a packagist account must be created and linked to their GitHub account. Once linked, creating releases in the module will automatically create a package that can be installed in `composer.local.json`.

Example: https://packagist.org/packages/joncrain/mr-manifests

```sh
COMPOSER=composer.local.json composer require joncrain/mr-manifests:^1.0
composer dumpautoload --no-dev
```

To include packages in the [munkireport project](https://packagist.org/packages/munkireport/) submit a request to @bochoven.