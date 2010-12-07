MobileOrg for Android supports some scripting features

* Invoking the capture interface from outside the application
Start the capture screen by invoking the following action:  com.matburt.mobileorg.CAPTURE
It also takes a intent extra called 'txtValue' that will pre-populate the Capture interface's text box

Here's an example of a Python [[ASE/SL4A|http://code.google.com/p/android-scripting/]] script that captures a note via the speech system and sends it to the capture interface

```python
  import android
  droid = android.Android()
  message = droid.recognizeSpeech("Capture New Note").result
  a = droid.startActivity("com.matburt.mobileorg.CAPTURE", None, None, {'txtValue':message}, False)
```

How to remind yourself that you have captured new items en route

* When back on your Computer at home you might already have forgotten about your newly captured items. If you have already synced, these show up in the file from-mobile.org, but contain no TAGs or TODO keywords. Therefore they probably won't show up in your Agenda View in Emacs. What I do to remind myself about the new entries that need to be refiled etc., is letting a Cronjob probe if there are some new items in the file and print its content directly to the desktop with Conky.

* First you need a script that regularly executes org-mobile-pull (on that occasion you can also do a fresh push):

```bash
   #!/bin/bash
   emacs --batch --load ~/.emacs --eval "(org-mobile-pull)" --eval "(org-mobile-push)"
```
