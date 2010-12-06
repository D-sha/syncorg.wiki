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

