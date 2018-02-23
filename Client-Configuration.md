MunkiReport reads its preferences from `/Library/Preferences/MunkiReport`

### scriptTimeOut

By default, MunkiReport kills a script if it takes longer than 10 seconds to run. You can override this behaviour by adding the `scriptTimeOut` preference key. The entry should consist of an integer containing the number of seconds that a script can run.

```
defaults write /Library/Preferences/MunkiReport scriptTimeOut 30
```