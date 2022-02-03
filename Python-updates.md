Overview on the module updates that handle the removal of Python 2 in macOS 12.3

Status can be:
- Pending: needs investigation
- No python: the module does not rely on python
- Fixed: a non-python solution is applied
- Symlink: the python script is updated to point to `/usr/local/munkireport/munkireport-python2`

| Module | Status | Version |
| ------ | -------| --------|
munkireport/applications | Pending |   |
munkireport/appusage | Fixed | v2.3  |
munkireport/ard | Pending |   |
munkireport/backup2go | Pending |   |
munkireport/bluetooth | Pending |   |
munkireport/caching | Pending |   |
munkireport/certificate | Pending |   |
munkireport/comment | No python |   |
munkireport/crashplan | Pending |   |
munkireport/deploystudio | Pending |   |
munkireport/detectx | Pending |   |
munkireport/devtools | Pending |   |
munkireport/directory_service | Pending |   |
munkireport/disk_report | Pending |   |
munkireport/displays_info | Pending |   |
munkireport/event | No python |   |
munkireport/extensions | Pending |   |
munkireport/fan_temps | Pending |   |
munkireport/filevault_escrow | Pending |   |
munkireport/filevault_status | Pending |   |
munkireport/findmymac | Pending |   |
munkireport/firewall | Pending |   |
munkireport/firmware_escrow | Pending |   |
munkireport/fonts | Pending |   |
munkireport/gpu | Pending |   |
munkireport/gsx | Pending |   |
munkireport/homebrew | Pending |   |
munkireport/homebrew_info | Pending |   |
munkireport/ibridge | Pending |   |
munkireport/installhistory | Pending |   |
munkireport/inventory | Pending |   |
munkireport/laps | Symlink | v2.0  |
munkireport/localadmin | Pending |   |
munkireport/location | Pending |   |
munkireport/machine | Pending |   |
munkireport/managedinstalls | Symlink | v3.0  |
munkireport/mbbr_status | Symlink | v2.0  |
munkireport/mdm_status | Symlink | v2.0  |
munkireport/munki_facts | Symlink | v2.0  |
munkireport/munkiinfo | Symlink | v2.0  |
munkireport/munkireport | Symlink | v4.0  |
munkireport/munkireportinfo | Symlink | v2.0  |
munkireport/network | Symlink | v4.0  |
munkireport/network_shares | Symlink | v2.0  |
munkireport/power | Symlink | v7.0  |
munkireport/printer | Symlink | v2.0  |
munkireport/profile | Symlink | v3.0  |
munkireport/reportdata | Pending |   |
munkireport/sccm_status | Pending |   |
munkireport/security | Symlink | v7.0  |
munkireport/sentinelone | Pending |   |
munkireport/sentinelonequarantine | Pending |   |
munkireport/smart_stats | Symlink | v2.0  |
munkireport/softwareupdate | Symlink | v2.0  |
munkireport/sophos | Symlink | v2.0  |
munkireport/supported_os | Pending |   |
munkireport/tag | Pending |   |
munkireport/timemachine | Symlink | v3.0  |
munkireport/usage_stats | Symlink | v2.0  |
munkireport/usb | Symlink | v2.0  |
munkireport/users | Pending |   |
munkireport/user_sessions | Symlink | v2.0  |
munkireport/warranty | Pending |   |
munkireport/wifi | Symlink | v2.0  |