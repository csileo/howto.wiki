**Warning: this will permanently delete all data on the USB flash drive.**

I assume that the USB flash drive is named `/dev/sdf` (partition 1 is then `/dev/sdf1`).  
In a shell, write:
```
transmission-cli -w /tmp \
http://cdimage.debian.org/debian-cd/7.8.0-live/amd64/bt-hybrid/debian-live-7.8.0-amd64-gnome-desktop.iso.torrent \
> /dev/null 2>&1 &
while ! [ -f /tmp/debian-live-7.8.0-amd64-gnome-desktop.iso ] ; do \
sleep 1 ; done ; pkill -INT transmission-cl
cp /tmp/debian-live-7.8.0-amd64-gnome-desktop.iso /dev/sdf
sync
rm -f /tmp/debian-live-7.8.0-amd64-gnome-desktop.iso
rm -f ~/.config/transmission/torrents/debian-live-7.8.0-amd64-gnome-desktop.iso.*.torrent
rm -f ~/.config/transmission/resume/debian-live-7.8.0-amd64-gnome-desktop.iso.*.resume
```