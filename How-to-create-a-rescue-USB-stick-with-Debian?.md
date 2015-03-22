I assume that the USB stick is named `/dev/sdf`.  
In a shell, write:
```
transmission-cli -w . http://cdimage.debian.org/debian-cd/7.8.0-live/amd64/bt-hybrid/debian-live-7.8.0-amd64-gnome-desktop.iso.torrent
cp debian-live-7.8.0-amd64-gnome-desktop.iso /dev/sdf
sync
rm -f debian-live-7.8.0-amd64-gnome-desktop.iso
rm -f debian-live-7.8.0-amd64-gnome-desktop.iso.torrent
```
Copyright (C) Cedric SILEO  
[Licence: GPL v3](../blob/master/LICENSE.md)