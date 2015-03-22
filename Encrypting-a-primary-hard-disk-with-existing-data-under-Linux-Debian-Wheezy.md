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
cryptsetup -h sha512 -c aes-cbc-plain -s 256 luksFormat /dev/sdg1
cryptsetup luksOpen /dev/sdg1 backup
pv -tpreb /dev/zero | dd of=/dev/mapper/backup bs=128M
mkfs.ext4 -L backup /dev/mapper/backup
```
To choose the fastest encryption, run a benchmark (see [this blog](http://blog.wpkg.org/2009/04/23/cipher-benchmark-for-dm-crypt-luks/)).
