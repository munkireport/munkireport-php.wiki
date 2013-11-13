For this howto, we're going to create a module that collects the ARD info fields as requested in [issue #3](https://github.com/munkireport/munkireport-php/issues/3). Make sure you have munkireport setup properly on the client you're developing on.

## The data

The ARD info fields are stored in `/Library/Preferences/com.apple.RemoteDesktop.plist`. There are four possible keys in this file: Text1, Text2, Text3 and Text4. For this module, collecting the data is easy: the data is already present in a parseable form. We just need to point munkireport to the file and we're set.

## Configure the client

Munkireport stores its configuration in `/Library/Preferences/MunkiReport.plist`. The items that the client uploads to the server are in a dict called `ReportItems`.

We'll use `ard_model` as key (more on that later), and the path to the Remote Desktop preferences as value:

```bash
sudo defaults write /Library/Preferences/MunkiReport.plist ReportItems -dict-add ard_model "/Library/Preferences/com.apple.RemoteDesktop.plist"
```

Munkireport now 'knows' about the ARD preference file, and it will try to put it on the server during postflight:

```bash
sudo /usr/local/munki/postflight 
Requesting ard_model
Need to update ard_model
Sending items
Server: Starting: ard_model
Server: Model not found: ard_model
```
