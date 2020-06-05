As of MunkiReport 5.0, by default a [launchdaemon](https://github.com/munkireport/munkireport-php/blob/master/public/assets/client_installer/payload/Library/LaunchDaemons/com.github.munkireport.runner.plist) gets installed that checks for the existence of a file: `/Users/Shared/.com.github.munkireport.run`. 

If this file exists, the LaunchDaemon will then run `/usr/local/munkireport/munkireport-runner` which is what the client uses to run the client scripts and send updated information to the server.

An admin who wishes more control over when the runner runs will need to either setup their own LaunchDaemon (or other recurring task) that will either `touch /Users/Shared/.com.github.munkireport.run` _or_ setup a new LaunchDaemon to simply run the runner. 

The article [[Using MunkiReport with Jamf]] gives an example of how to trigger the run with Jamf Pro.