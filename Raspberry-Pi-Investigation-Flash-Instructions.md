This page provides information on how to flash the Raspberry Pi images built using the instructions found on the [Raspberry Pi Investigation Build Instructions](#)

# Copying the binaries to an SD card (or eMMC)

After the build completes, the bootloader, kernel and rootfs image files can be found in **/deploy/images/$MACHINE** with **MACHINE** coming from your **local.conf**.

The meta-rpi/scripts directory has some helper scripts to format and copy the files to a microSD card.

See [this post](https://jumpnowtek.com/rpi/Working-with-the-raspberry-pi-compute.html) for an additional first step required for the [RPi Compute](https://www.raspberrypi.org/products/compute-module/) eMMC. wiki page.

# Copying the binaries to an SD card (or eMMC)

After the build completes, the bootloader, kernel and rootfs image files can be found in **/deploy/images/$MACHINE** with **MACHINE** is coming from your **local.conf**.

The _meta-rpi/scripts_ directory has some helper scripts to format and copy the files to a microSD card.

See [this post](https://jumpnowtek.com/rpi/Working-with-the-raspberry-pi-compute.html) for an additional first step required for the [RPi Compute](https://www.raspberrypi.org/products/compute-module/) eMMC.