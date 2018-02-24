MunkiReport reads its configuration info from the "MunkiReport" preferences domain. By default, this info is stored in /Library/Preferences/MunkiReport, but you can also use MCX, configuration profiles, or /private/var/root/Library/Preferences/MunkiReport, or a combination of these locations with the normal defaults precedence:

- MCX/Configuration profiles
- /private/var/root/Library/Preferences/ByHost/MunkiReport.XXXXXX.plist
- /private/var/root/Library/Preferences/MunkiReport.plist
- /Library/Preferences/MunkiReport.plist

Below are the supported configuration items:

### BaseUrl

BaseUrl tells MunkiReport where to find the MunkiReport server. It contains the full url to the server (and subdirectory) ending in a slash (/).

```
defaults write /Library/Preferences/MunkiReport BaseUrl 'https://yourserver/munkireport/'
```

### ReportItems

### Passphrase

If you have the MunkiReport server configured to use passphrases, you need to set these on the client to allow it to report in.

```sh
defaults write /Library/Preferences/MunkiReport Passphrase 'mysecretpassphrase'
```

### scriptTimeOut

By default, MunkiReport kills a script if it takes longer than 10 seconds to run. You can override this behaviour by adding the `scriptTimeOut` preference key. The entry should consist of an integer containing the number of seconds that a script can run.

```
defaults write /Library/Preferences/MunkiReport scriptTimeOut 30
```

### UseMunkiAdditionalHttpHeaders

If the munki repository and MunkiReport are served from the same server, it may be necessary to use the headers set in munki.

```
defaults write /Library/Preferences/MunkiReport UseMunkiAdditionalHttpHeaders -bool true
```
