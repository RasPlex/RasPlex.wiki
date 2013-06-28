# Custom PlexHT builds


Custom PlexHT builds can be used by utilizing the writable storage partition.

Place your files as follows:

 original folder  | override folder
 ---------------- | ----------------
  `/usr/lib/plexhometheater`  | `/storage/debug/plexht`
 `/usr/share/xbmc` | `/storage/debug/plexht/xbmc`  

PlexHT has to be restarted to get your stuff to replace the original ones.

This can be achived by:

 * kill `plexhometheater` via
    * `killall plexhometheater`
 * restarting your Raspberry Pi

To deactivate your own builds just remove / rename the corresponding folders.