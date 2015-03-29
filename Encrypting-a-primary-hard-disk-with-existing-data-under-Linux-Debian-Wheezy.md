# Preambule
You need a second hard disk to do the following.  
I assume that the primary hard disk is named /dev/sdf (partition 1 is then /dev/sdf1) and the secondary hard disk is named /dev/sdg (partition 1 is then /dev/sdg1).

*Warning: this will permanently delete all data on the second hard disk.*

# Booting in rescue mode
[See here to boot in rescue mode with an USB flash drive.](https://github.com/csileo/howto/wiki/Booting-in-rescue-mode-under-Linux-Debian-Wheezy)

# Preparing the secondary hard disk (once)
*For safety reasons, the following parameters are not the parameters I usually use for encryption.*
```
(echo o; echo n; echo p; echo 1; echo; echo; echo w) | fdisk /dev/sdg
\# For the following, remember to write YES in uppercase
cryptsetup -h sha512 -c aes-cbc-plain -s 256 luksFormat /dev/sdg1
cryptsetup luksOpen /dev/sdg1 backup
pv -tpreb /dev/zero | dd of=/dev/mapper/backup bs=128M
mkfs.ext4 -L backup /dev/mapper/backup
```
To choose the fastest encryption, run a benchmark (see [this blog](http://blog.wpkg.org/2009/04/23/cipher-benchmark-for-dm-crypt-luks/)).

# Transferring the data to the secondary hard disk

```
mkdir /mnt/sdf /mnt/sdg
mount /dev/sdf1 /mnt/sdf
mount /dev/mapper/backup /mnt/sdg
rsync -avixHAXSD --delete /mnt/sdf/ /mnt/sdg/
```

# Encrypting the primary hard disk

```
umount /mnt/sdf
\# The following command will create 2 partitions :
\# primary 1 = 256M, linux, bootable (for boot)
\# primary 2 = 40G, linux (encrypted, for system)
(echo o ; echo n ; echo p ; echo 1 ; echo ; echo +256M ; echo n ; echo p ; echo 2 ; echo ; echo +40G ; echo a ; echo 1 ; echo w) | fdisk /dev/sdf
\# if unencrypted data before :
dd if=/dev/urandom of=/dev/sdf1 bs=128M
mkfs.ext2 -L boot /dev/sdf1
\# For the following, remember to write YES in uppercase
cryptsetup -h sha512 -c aes-cbc-plain -s 256 luksFormat /dev/sdf2
cryptsetup luksOpen /dev/sdf2 computer
pv -tpreb /dev/zero | dd of=/dev/mapper/computer bs=128M
mkfs.ext4 -L computer /dev/mapper/computer
```

# Transferring the data back to the primary hard disk

```
mount /dev/mapper/computer /mnt/sdf
mount /dev/sdf1 /mnt/sdf/boot
rsync -avixHAXSD --delete /dev/sdg/ /mnt/sdf/
```

# Updating the hard disk boot

```
cd /mnt/sdf
mount --bind /dev dev
mount --bind /dev/pts dev/pts
mount --bind /sys sys
mount --bind /proc proc
chroot .

\# add correct fstab :
\#/dev/mapper/computer /               ext4    noatime,relatime,barrier=0,commit=100,errors=remount-ro 0       2
\#UUID=695dabff-4d46-487c-b135-601ace6d973e       /boot   ext2    defaults        0       1
\# add correct crypttab
computer UUID=ca108ce0-f5c4-418c-bfc6-5bd623cb5e51      none    luks
\#computer UUID=ca108ce0-f5c4-418c-bfc6-5bd623cb5e52      /root/keyfile    luks

\#ADD to /etc/initramfs-tools/modules

ehci_pci
usbcore
usb_common
xhci_hcd
uhci_hcd
ehci_hcd
ohci_hcd
usbhid
hid_generic

\# update-initramfs is disabled on live cd
update-initramfs.orig.initramfs-tools -u
update-grub
grub-install /dev/sdf

exit
reboot
```


# Allowing password via SSH at boot time
```
apt-get install dropbear busybox

mkdir -p /etc/initramfs-tools/root/.ssh/
chmod g-rx,o-rx /etc/initramfs-tools/root/
chmod g-rx,o-rx /etc/initramfs-tools/root/.ssh
cp ~/.ssh/authorized_keys /etc/initramfs-tools/root/.ssh/
chown root:root /etc/initramfs-tools/root/.ssh/authorized_keys
sed -i 's/NO_START=1/NO_START=0/g' /etc/default/dropbear

\# add "pre-up ip addr flush dev eth0" in /etc/network/interfaces
\# replace xxx par ip
echo "export IP=192.168.1.xxx::192.168.1.1:255.255.255.0:`hostname`:eth0" > /etc/initramfs-tools/conf.d/network_config

dpkg-divert --rename --divert /usr/share/initramfs-tools/dropbear.original /usr/share/initramfs-tools/scripts/init-premount/dropbear
cp /usr/share/initramfs-tools/dropbear.original /usr/share/initramfs-tools/scripts/init-premount/dropbear

sed -i 's@^/sbin/dropbear@/sbin/dropbear -p NEW_PORT@g' /usr/share/initramfs-tools/scripts/init-premount/dropbear

cd /etc/initramfs-tools/hooks
\# Thanks to https://projectgus.com/2013/05/encrypted-rootfs-over-ssh-with-debian-wheezy/
wget --no-check-certificate https://projectgus.com/files/headless_cryptroot/mount_cryptroot
chmod u+x,g+x,o-r /etc/initramfs-tools/hooks/mount_cryptroot
/usr/lib/dropbear/dropbearconvert openssh dropbear /etc/ssh/ssh_host_rsa_key /etc/dropbear/dropbear_rsa_host_key
/usr/lib/dropbear/dropbearconvert openssh dropbear /etc/ssh/ssh_host_dsa_key /etc/dropbear/dropbear_dss_host_key

mkdir -p /etc/initramfs-tools/etc/dropbear/
cp -f /etc/dropbear/dropbear_* /etc/initramfs-tools/etc/dropbear/

\# update-initramfs is disabled on live cd
update-initramfs.orig.initramfs-tools -u
update-grub
grub-install /dev/sdf

exit
reboot


update-rc.d dropbear remove
update-rc.d busybox remove
```
