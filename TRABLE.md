### 1
(LiveSuit:2423): Gtk-WARNING **: Attempting to store changes into `/root/.local/share/recently-used.xbel', but failed: Failed to create file '/root/.local/share/recently-used.xbel.3O036Y': No such file or directory

(LiveSuit:2423): Gtk-WARNING **: Attempting to set the permissions of `/root/.local/share/recently-used.xbel', but failed: No such file or directory

(LiveSuit:2423): Gtk-WARNING **: Attempting to store changes into `/root/.local/share/recently-used.xbel', but failed: Failed to create file '/root/.local/share/recently-used.xbel.JK036Y': No such file or directory

(LiveSuit:2423): Gtk-WARNING **: Attempting to set the permissions of `/root/.local/share/recently-used.xbel', but failed: No such file or directory



By default /root/.local/share directory does not exist. The warning is given because a file can not be created if its directory does not exist. I solved this by running:

Code:

# sudo mkdir /root/.local /root/.local/share

Which creates the directories gedit is trying to write in (gedit keeps a log of recently used files, and as you are running as root because of the sudo or gksudo command it is trying to write this in the root user homedir).

(https://ubuntuforums.org/showthread.php?t=1788133)