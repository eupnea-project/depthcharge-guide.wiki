**If your system has successfully booted, proceed with the following steps:**

1. Set up an internet connection.
2. **Audio:**
   2.1. Check if audio works. If all audio devices (internal + external, mic + speakers) work correctly, you can
   skip the next step.  
   2.2. **IF** some audio devices do not work correctly, follow the instructions
   in [this repository](https://github.com/weirdTreeThing/chromebook-linux-audio). If that link doesn't work, find the
   Chrultrabook community online and ask them for help.
3. **Non-audio hardware:**  
   3.1. Check if all devices work (touchscreen, touchpad, keyboard, keyboard backlight, etc.). Keep in mind that not
   all hardware will necessarily behave the same as it did in ChromeOS.
   3.2. If some device doesn't work, check your kernel config for an option to enable it.
4. **Keyboard layout:** As of time of writing, [keyd](https://github.com/rvaiya/keyd) is an excellent choice to remap
   the keys, as not all keyactions translate 1:1 from ChromeOS into Linux.
5. **IF** you created an image instead of directly mounting the usb, expand the last partition to fill the whole drive
   and do not forget to expand the filesystem inside that partition.
6. If you want to install to the internal drive, use `dd` to flash the entire usb to internal with: `dd if=/dev/your_entire_usb of=/dev/your_entire_internal_drive` Replace `your_entire_usb` and `your_entire_internal_drive` with the appropriate device names. Do **NOT** just flash partitions, flash the entire drive.  
    6.1. **DO NOT DO THIS:** `dd if=/dev/sda1 of=/dev/mmcbl0p1`  
    6.2. **DO this:** `dd if=/dev/sda of=/dev/mmcbl0`  