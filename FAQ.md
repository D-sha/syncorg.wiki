### Where are files located on the phone in case I want to resync and start over?

 A: The files are located under: /data/data/com.matburt.mobileorg/files if you choose the internal storage option, or /sdcard/mobileorg if you choose the sdcard option under settings.  You can also clear the application's data from Settings -> Applications

### I want to synchronize mobileorg with files on my sdcard or using Dropbox, how do I do this?

A:  You should download a file manager and locate the full path, on most android phones the sdcard is at /sdcard.  If you use Dropbox it will download to /sdcard/dropbox/... by default.  Then select the SD Card Synchronizer and configure it with this path.

### How do I get org-mode to execute org-mobile-pull automatically?

A: To get org-mode to pull at startup and monitor the file mobileorg writes to, add the following to your Emacs configuration:
<pre><code>(org-mobile-pull) ;; run org-mobile-pull at startup

(defun install-monitor (file secs)
  (run-with-timer
   0 secs
   (lambda (f p)
     (unless (&lt; p (second (time-since (elt (file-attributes f) 5))))
       (org-mobile-pull)))
   file secs))

(install-monitor (file-truename
                  (concat
                   (file-name-as-directory org-mobile-directory)
                          org-mobile-capture-file))
                 5)

;; Do a pull every 5 minutes to circumvent problems with timestamping
;; (ie. dropbox bugs)
(run-with-timer 0 (* 5 60) 'org-mobile-pull)
</code></pre>

### How do I get org-mode to execute org-mobile-push automatically?

A: The code below will check if an org file that was saved is in the mobile agenda list and if it is the case it will set an idle timer to schedule a sync 30 seconds in the future. This will make it possible to do a chain of edits in several file, resulting in Emacs running push only once after it has been idle for the specified number of seconds. 

<pre><code>(defvar org-mobile-push-timer nil
  "Timer that `org-mobile-push-timer' used to reschedule itself, or nil.")

(defun org-mobile-push-with-delay (secs)
  (when org-mobile-push-timer
    (cancel-timer org-mobile-push-timer))
  (setq org-mobile-push-timer
        (run-with-idle-timer
         (* 1 secs) nil 'org-mobile-push)))

(add-hook 'after-save-hook 
 (lambda () 
   (when (eq major-mode 'org-mode)
     (dolist (file (org-mobile-files-alist))
       (if (string= (expand-file-name (car file)) (buffer-file-name))
           (org-mobile-push-with-delay 30)))
   )))

(run-at-time "00:05" 86400 '(lambda () (org-mobile-push-with-delay 1))) ;; refreshes agenda file each day
</code></pre>

