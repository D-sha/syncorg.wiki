### Getting Started ###
Before using MobileOrg, please read its section in the [org-mode documentation](http://orgmode.org/manual/MobileOrg.html#MobileOrg).

Then visit our Documentation and FAQ:

**[Documentation](https://github.com/matburt/mobileorg-android/wiki/Documentation)**

**[[FAQ]]**

If you still have problems, feel free to post on the mailing list:

**[Mailing list](https://groups.google.com/forum/?fromgroups#!forum/mobileorg-android)**

### How to get it ###

MobileOrg for Android is now available from the Android market, browse to the following link from your phone or scan the QR Code at the bottom of the page:

[MobileOrg in the Android Market on your Phone](market://search?q=pname:com.matburt.mobileorg)

[MobileOrg in the Android Market on the web](https://market.android.com/details?id=com.matburt.mobileorg)

[MobileOrg on F-Droid](https://f-droid.org/repository/browse/?fdfilter=mobileorg&fdid=com.matburt.mobileorg)

There's also a donate version!

If the market link isn't available to you, you may also download the APK directly by clicking the following link

[MobileOrg Direct Download](http://matburt.net/files/MobileOrg-release.apk)

Starting with MobileOrg 0.9.5, all releases are available at 

[MobileOrg Release Archive](http://matburt.net/files/MobileOrg/)


### 0.9.7 Release Notes ###

- Many bug fixes
- Calendar improvements
- Pull data from Calendar
- SSH Key based auth
- Dynamic Agenda
- All new capture widget
- Support inherited tags
- Font size preferencees

### 0.9.6 Release Notes ###

A bugfix release for 0.9.5

Changes for 0.9.6:

- Fix error reporting in Dropbox Synchronizer
- Fix UI inconsistency on capture screen
- Fix a bug that would lose the payload when
  changing screen orientation in capture
- Fix an issue with Calendar synchronization
  regarding including entries that don't have
  a TODO keyword
- Fix a bug where the sdcard synchronizer would
  use the parent folder of the folder actually
  selected


### 0.9.0 Release Notes ###

MobileOrg has gone through a lot of changes recently. Because of this you will need to re-synchronize all of your org files.

Some of the new features:

- New Storage System (org content is now stored in the database)
- Search Support
- Encryption Support
- Synchronize over SSH/SCP
- Synchronize over UbuntuOne
- Calendar Integration (with reminders)
- Locale/Tasker Plugin
- Self-signed ssl webdav certificates
- Edit tags
- Capture only mode
- Complete UI revamp
- Spanish translation
- Improved synchronization system
- Improved edit and capture modes
- Full documentation in wiki

Check out the "Settings" menu for new options.

### Features ###
* Tested to work with Android versions 1.5 - Honeycomb.
* Works on all tablets
* Synchronization
  * Setup wizard that walks you through connecting to your org files
  * Sync files from sdcard
  * Sync files from a WebDAV server
  * Sync files from Dropbox
  * Sync files from Ubuntu One
  * Sync files from an SSH server
  * Choose not to sync files (Capture-only)
  * Sync files in the background on a pre-defined schedule
  * Decrypting encrypted org files via integration with [Android Privacy Guard](http://www.thialfihar.org/projects/apg/). Encrypted files must end in one of three file extensions: gpg, enc, or pgp
  * Sync scheduled and deadline entries to Android's calendar
* Viewing
  * Drill down into the document hierarchy
  * Long click to view or edit a node
  * Display nodes (and sub-nodes) in zoomable "webpage"
  * Show and edit TODO states, Priority, Title/Heading, Tags and body text
  * Show Scheduled or Due dates
  * Search
* Capturing
  * Support for capturing notes
  * Capture a web page (or any other "share" mechanism) to a note via the "Share Page" item in the Android Browser menu
  * Call the Capture interface using Intents. See [[Scripting]] for details.
* Locale/Tasker Integration
* Languages supported
  * English
  * German
  * Spanish

### Known Issues ###

For a list of known issues, please see the [issue tracker](https://github.com/matburt/mobileorg-android/issues). Before posting any new issues, please check the [[FAQ]] and search the issue tracker. Someone might have already reported a similar problem.

### Contributing ###

We would like your help!

If you want to contribute, have a look at the issue tracker to get a general feel for the status of the project. Below is a list of features we would like to see contributions for. Feel free to contact [Matburt](https://github.com/matburt) or [hdweiss](https://github.com/hdweiss) for additional details on how to contribute. Especially if you are skilled in elisp, please contact us!

Before getting started you should check out the HACKING file in our main repo:
[HACKING](https://github.com/matburt/mobileorg-android/blob/master/HACKING.md)

#### Future ideas (Want to contribute?  Pick one of these) ####
* Extending org-mobile with new features
* Git synchronizer
* Integrate with [ASE](http://code.google.com/p/android-scripting/) for possible Org Babel Support
* Location awareness possibly with the new [google-maps package for Emacs](http://julien.danjou.info/software/google-maps.el)
* Implement new widget that supports capturing notes and triggering synchronization
* Translate strings to a new language or update incomplete translations

#### Contributing Guidelines ####

- Fork this repository and submit a merge request with the completed feature
- Please use 4 character spaces and no hard tabs