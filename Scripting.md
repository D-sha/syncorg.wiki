MobileOrg for Android supports some scripting features

** Invoking the capture interface from outside the application**

Start the capture screen by invoking the following action:  **com.matburt.mobileorg.CAPTURE**
It also takes a intent extra called 'txtValue' that will pre-populate the Capture interface's text box

Here's an example of a Python [[ASE/SL4A|http://code.google.com/p/android-scripting/]] script that captures a note via the speech system and sends it to the capture interface

```python
  import android
  droid = android.Android()
  message = droid.recognizeSpeech("Capture New Note").result
  a = droid.startActivity("com.matburt.mobileorg.CAPTURE", None, None, {'txtValue':message}, False)
```

**How to remind yourself that you have captured some new items en route?**

* When back on your Computer at home you might already have forgotten about your newly captured items. If you have already synced, these show up in the file from-mobile.org, but contain no TAGs or TODO keywords. Therefore, they probably won't show up in your Agenda Views in Emacs. What I do to remind myself about the new entries that need to be refiled etc., is letting a Cronjob probe if there are some new items in the file and print its content directly onto the desktop with Conky. The following will not work with Windows, I don't know about Mac. Anyway, you have to install Conky.

* First you need a script that regularly executes org-mobile-pull (on that occasion you can also do a fresh push):

```bash
   #!/bin/bash
   emacs --batch --load ~/.emacs --eval "(org-mobile-pull)" --eval "(org-mobile-push)"
```
Save the script under ~/bin/org-mobile-sync/org-mobile-pullpush.sh (or whatever).

* Second, create a script that checks if from-mobile.org has some content and starts Conky to display it:

```bash
   #!/bin/bash                                                                     
   ORGFILE="/home/sven/Dropbox/myconf/from-mobile.org" # replace that path according to your needs.
   KILLNR="$(ps ax | grep "conky -c .*conkyrc-mobile" | grep -v grep | sed 's/ pts.*//g')"
   NEWTASK="$(cat $ORGFILE | grep -v auto-revert | grep -v ^$ | grep -v 20[0-9][0-9])"

   if [ -n "$NEWTASK" ];
   then
       if [ -n "$KILLNR" ];
       then
           exit
       else
           conky -c ~/.conkyrc-mobile &
       fi
   else
       if [ -n "$KILLNR" ];
       then
           kill $KILLNR
       else
           exit
       fi
   fi
```
Save this one under ~/bin/org-mobile-sync/conky-mobile.sh (or whatever). Note that my from-mobile.org contains the first line -*- mode: auto-revert; mode: org; -*- If you don't use auto-revert you can delete the respective pipe in the definition of NEWTASK.

* Third, you need a special config-file for Conky with the name given in the above script (~/.conkyrc-mobile):

```bash
own_window yes
own_window_type override
own_window_transparent yes
own_window_hints undecorated,below,sticky,skip_taskbar,skip_pager
double_buffer yes
use_spacer right
use_xft yes
xftfont DejaVu Sans:size=18
xftalpha 0.8
text_buffer_size 2048
update_interval 3.0
draw_shades no
draw_outline no # amplifies text if yes
draw_borders no
uppercase no
border_margin 9
border_width 10
default_color grey
own_window_colour brown
own_window_transparent yes
alignment top_right
gap_x 10
gap_y 10
TEXT
$color
${Color green}NEW TASKS
${execi 10 cat /home/sven/Dropbox/myconf/from-mobile.org | grep -v auto-revert \
| grep -v ^$ | grep -v 20[0-9][0-9]}$color
```

* Fourth, set up the cronjobs, here is how my crontab looks like:

```bash
  */30 * * *	* sh /home/sven/bin/org-mobile-sync/org-mobile-pullpush.sh >/dev/null 2>&1
  */35 * * * * DISPLAY=:0.0 /home/sven/bin/org-mobile-sync/conky-mobile.sh >/dev/null 2>&1
```

 