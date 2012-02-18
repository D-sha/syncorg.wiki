# Setting up the Synchronizers

# MobileOrg Setup

When you start MobileOrg for the first time you will be presented with the new setup wizard

![First run wizard](http://matburt.net/org-screen-captures/wizard-start.png)

From here you can select where you would like to synchronize your org files from.

# Basic Synchronization Requirements and Behavior

Assuming you use a mode other than **Capture Only** you will need to configure org-mode to push your files to the location that they will be synchronized from.  Read the following section in the org-mode manual for details:

http://orgmode.org/manual/MobileOrg.html#MobileOrg

When notes are captured in MobileOrg, or when edits are made they will be stored in a file called **mobileorg.org** which org-mode knows how to parse.

# Synchronizing From WebDAV

Select the "WebDAV" option from the main wizard screen and you will be presented with the webdav configuration screen

![Webdav setup](http://matburt.net/org-screen-captures/wizard-webdav-config.png)

# Synchronizing From Dropbox

[How to set up Dropbox access](https://github.com/matburt/mobileorg-android/wiki/Setup-Dropbox)

# Synchronize From an SSH Server

Select the "SSH" option from the main wizard

![SSH Setup](http://matburt.net/org-screen-captures/wizard-ssh-config.png)

# Synchronize From an SD Card

Select the "SD card" option from the main wizard

![SDCard Browser 1](http://matburt.net/org-screen-captures/wizard-sdcard-browse.png)

Click the directory to enter that part of the directory tree.  Once you find the folder that contains your index.org file...

![SDCard Browser 2](http://matburt.net/org-screen-captures/wizard-sdcard-browse-select.png)

Place a checkmark by it and select "Done"

# No Synchronization (Capture Only)

Select the "Capture only" option from the main wizard

![Capture Only Message](http://matburt.net/org-screen-captures/wizard-captureonly-config.png)

No further configuration is necessary for the capture only synchronizer