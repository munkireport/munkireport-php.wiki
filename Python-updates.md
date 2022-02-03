Overview on the module updates that handle the removal of Python 2 in macOS 12.3

Status can be:
- Pending: needs investigation
- No python: the module does not rely on python
- Fixed: a non-python solution is applied
- Symlink: the python script is updated to point to `/usr/local/munkireport/munkireport-python2`

| Module | Status | Version |
| ------ | -------| --------|
munkireport/applications | Symlink | v3.0  |
munkireport/appusage | Fixed | v2.3  |
munkireport/ard | Symlink | v4.0  |
munkireport/backup2go | No python |   |
munkireport/bluetooth | Symlink | v3.0  |
munkireport/caching | No python |   |
munkireport/certificate | No python |   |
munkireport/comment | No python |   |
munkireport/crashplan | Symlink | 3.0  |
munkireport/detectx | No python |   |
munkireport/devtools | Symlink | v2.0  |
munkireport/directory_service | No python |   |
munkireport/disk_report | Symlink | v4.0  |
munkireport/displays_info | Symlink | v3.0  |
munkireport/event | No python |   |
munkireport/extensions | Symlink | v2.0  |
munkireport/fan_temps | Symlink | v2.0  |
munkireport/filevault_escrow | No python |   |
munkireport/filevault_status | Symlink | v2.0  |
munkireport/findmymac | No python |   |
munkireport/firewall | Symlink | v2.0  |
munkireport/firmware_escrow | No python |   |
munkireport/fonts | Symlink | v2.0  |
munkireport/gpu | Symlink | v2.0  |
munkireport/homebrew | Fixed | v1.4  |
munkireport/homebrew_info | Fixed | v1.4  |
munkireport/ibridge | Symlink | v2.0  |
munkireport/installhistory | No python |   |
munkireport/inventory | Symlink | v5.0  |
munkireport/laps | Symlink | v2.0  |
munkireport/localadmin | Pending |   |
munkireport/location | No python |   |
munkireport/machine | No python |   |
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
munkireport/reportdata | No python |   |
munkireport/sccm_status | No python |   |
munkireport/security | Symlink | v7.0  |
munkireport/sentinelone | Pending |   |
munkireport/sentinelonequarantine | Pending |   |
munkireport/smart_stats | Symlink | v2.0  |
munkireport/softwareupdate | Symlink | v2.0  |
munkireport/sophos | Symlink | v2.0  |
munkireport/supported_os | No python |   |
munkireport/tag | No python |   |
munkireport/timemachine | Symlink | v3.0  |
munkireport/usage_stats | Symlink | v2.0  |
munkireport/usb | Symlink | v2.0  |
munkireport/users | Symlink | v2.0  |
munkireport/user_sessions | Symlink | v2.0  |
munkireport/warranty | No python |   |
munkireport/wifi | Symlink | v2.0  |