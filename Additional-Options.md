[Previous Page (Initial Setup)](https://github.com/oonqt/MBCord/wiki/Initial-Setup)

Upon completing the setup and hitting save, MBCord will be minimized to your system tray. 
Additional options can be accessed by right clicking (windows) or left clicking (macOS)

![Tray Options](https://i.memester.xyz/u/aahx.png)

## We'll now go through each option one-by-one and explain what they do

### Run at Startup
Checking this will allow MBCord to automatically start when you log onto your computer on supported operating systems.
At the moment, this is only available on Windows and macOS. This is possible on Linux with some manual setup, though this will vary from distro to distro.

### Display as Status
While checked, this will allow your status to be set to whatever you are watching/listening to. If unchecked, it will hide your activity until it is rechecked again.

### Use Time Elapsed
Normally, the rich presence card on your profile shows the time remaining for video/audio content. Enabling this option will display the elapsed time (how far in to) the audio/video content you are. 

### Set Ignored Libraries
Clicking this will bring up a window containing all of your libraries with switches next to them. Switching a switch to on for a library will ignore said library and will NOT set it as your status under any circumstance.

![Ignored Libraries Window](https://i.memester.xyz/u/e9m.png)

### Check for Updates
Clicking this will force check the GitHub for updates. By default, MBCord checks GitHub for updates every 15 minutes.

### Enable Debug Logging
Enabling debug logging will output some additional info when running the app. Debug logging uses up a lot of space, it is not recommended to leave this on unless you are instructed to for help debugging an issue. You do not need to restart the app after enabling/disabling this.

### Show Logs
This will open up the logs directory inside of your operating system's file browser. Username & password are scrubbed from logs, however remote session IP addresses are not. You may want to manually remove these if you don't want them out in the public. This note will be removed once IPs are scrubbed from the logs in the next release.

## Reset App
This will reset the app to how it came when you first ran it. This will wipe all configuration, credentials, etc.