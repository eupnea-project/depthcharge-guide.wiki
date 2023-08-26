### Getting a distro rootfs

> Note: Rootfs refers to the root file system, i.e. all files needed for the distro to boot into at least a tty
> environment.

Before proceeding, you need to acquire a distro rootfs. Please keep the following caveats in mind:

1. Some distros provide clean rootfs tars. However, cloud/server/container rootfs versions might require additional
   cleaning.
2. If you cannot find a rootfs, try to bootstrap the distro locally.
3. If you cannot find a rootfs or manually bootstrap the distro:  
    3.1. Mount the distro's live .iso file  
    3.2. Find the .squashfs file inside it. Beware that some live isos dont have squashfs images.  
    3.3. Extract the rootfs from the squashfs file  

### Extracting the rootfs onto the drive

Once you have your distro's rootfs, proceed with the steps below:

1. Mount the second partition of your drive, the one that was formatted in step 7
   in [preparing the boot medium](Preparing-the-boot-medium).
2. Extract the rootfs into the mounted partition. If you extract everything correctly, you should get the following
   results (replace `/mnt/usb_drive` with whatever directory you mounted the partition under).
   > Note: Some folders may be missing depending on the distro.

```
$ ls /mnt/usb_drive/
bin   dev  home  lib64  opt   root  sbin  sys  usr
boot  etc  lib   mnt    proc  run   srv   tmp  var
```

3. Chroot into the partition with `sudo chroot /mnt/usb_drive/` replace `/mnt/usb_drive` with whatever directory you
   mounted the partition under.
4. Create a new user with the following commands:  
   4.1. Create user: `useradd --create-home --shell /bin/bash insert_username` Replace insert_username with the desired
   username.  
   4.2. Set password: `passwd insert_username`  
   4.3. Add root permissions: `usermod -aG doas insert_username`. You might need to replace `sudo` with `wheel`  
   or `doas`, depending on your distro.  

<h3 align="right"><a href="Compiling-the-Linux-kernel">CONTINUE TO COMPILING THE LINUX KERNEL</a></h3>