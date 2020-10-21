As of MunkiReport v.5, MunkiReport does not require the installation of Munki to function. The only change that needs to be done is to trigger the MunkiReport Runner on a recurring basis. For those using Jamf, a simple Jamf Policy is well suited to triggering this.

***

_Note that for clients to check in, a MunkiReport server must be [[setup|Server Setup]] and the [[MunkiReport client package|Client setup]] must be installed on the machines in order for the script below to function. This can be distributed via Jamf as well, but distributing a package via Jamf is out of the scope of this article._

***

## Creating the Script in Jamf

In Jamf, navigate to `Settings : Computer Management : Scripts` and create a new script for MunkiReport.

Name the script and fill out any other optional fields, and select Python as the script type.

For the script contents, use the entire [`postflight` script](https://github.com/munkireport/munkireport-php/blob/master/public/assets/client_installer/payload/usr/local/munki/postflight) or use the following script, which will limit the run to every hour.

```sh
#!/bin/sh
# Run the munkireport runner every hour
filename=/Library/MunkiReport/Logs/MunkiReport.log
# Make sure the log file exists
test -e $filename || touch /Users/Shared/.com.github.munkireport.run
test -e $filename || touch $filename
# If the file is older than 60 minutes, run munkireport
if test "`find $filename -mmin +60`"; then
  touch /Users/Shared/.com.github.munkireport.run
fi
```

## Creating the Policy in Jamf

In Jamf, navigate to `Computers : Policies` and create a new policy for triggering MunkiReport.

Set the policy to trigger when desired. It is recommended that this be "Recurring Check-In", but that may be dependent on the current frequency of this check in. 

Add the script payload and connect to the script created for MunkiReport. 

Scope the Policy to the machines that you would like to check in. 