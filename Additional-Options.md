[Previous Page (Initial Setup)](https://github.com/oonqt/MBCord/wiki/Initial-Setup)

Upon completing the setup and hitting save, MBCord will be minimized to your system tray. 
Additional options can be accessed by right clicking (windows) or left clicking (macOS)

![Tray Options](https://i.memester.xyz/u/3xe.png)

## We'll now go through each option one-by-one and explain what they do

### Run at Startup
Checking this will allow MBCord to automatically start when you log onto your computer on supported operating systems.
At the moment, this is only available on Windows and macOS. This is possible on Linux with some manual setup, though this will vary from distro to distro.

### Display as Status
While checked, this will allow your status to be set to whatever you are watching/listening to. If unchecked, it will hide your activity until it is rechecked again.

### Set Ignored Libraries
Clicking this will bring up a window containing all of your libraries with switches next to them. Switching a switch to on for a library will ignore said library and will NOT set it as your status under any circumstance.

![Ignored Libraries Window](https://i.memester.xyz/u/e9m.png)

### Check for Updates
Clicking this will force check the GitHub for updates. By default, MBCord checks GitHub for updates every 15 minutes.

### Log Level
This dictates how verbose the logs will be, with debug being the most, and error being the least. By default, this is kept at info. Unless you are instructed to enable debug logging for troubleshooting purposes, it is highly recommended to leave it set to "info" or lower.

### Show Logs
This will open up the logs directory inside of your operating system's file browser. Username & password are scrubbed from logs, however remote session IP addresses are not. You may want to manually remove these if you don't want them out in the public. This note will be removed once IPs are scrubbed from the logs in the next release.

## Reset App
This will reset the app to how it came when you first ran it. This will wipe all configuration, credentials, etc.