# Installing the Raspberry Pi OS

There are many operating systems available to run on the Raspberry Pi, but we'll be using the latest version of the Raspberry Pi OS for this tutorial. There are also several different ways to install the OS on your Raspberry Pi, but the easiest is using the official [Raspberry Pi Imager](https://www.raspberrypi.org/documentation/installation/installing-images) software.

**Note**: What happened to N00BS (New Out Of the Box Software) for customizing the installation? That software has been discontinued, but [there are similar options available](https://www.makeuseof.com/noobs-multiple-operating-system-on-raspberry-pi-pinn/) for dual-boot or multi-boot installations.

## Installing with Raspberry Pi Imager

This is the simplest way to get Raspbian installed on your Raspberry Pi. [Official installation instructions](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) are available from the Raspberry Pi website.

### Step 1: Download Raspberry Pi Imager

From the [official Raspberry Pi Downloads page](https://www.raspberrypi.org/downloads/), download Raspberry Pi Imager for your OS (Windows, macOS, and Ubuntu apps are available).

### Step 2: Write the Image to Your SD Card

Next, open the Raspberry Pi Imager app and insert the microSD card into your computer. then choose an operating system to install. We'll stick with Raspberry Pi OS Lite (port of Debian Bullseye) for a headless Raspberry Pi in this case (you'll want the 64-bit version if you're using a Raspberry Pi 3, 4, or 400). Then choose your microSD card from the second button's modal, at which point the **WRITE** button will be available.

![Raspberry Pi Imager](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/raspberry-pi-imager.png)

Before writing the OS to the microSD card, click the gear icon in the bottom right of the window to include advanced settings for your OS. You'll first be prompted:

`Would you like to prefill the wifi password from the system keychain?`

I declined this option as I'll be adding this Raspberry Pi to a wired network. Next, check out the Advanced Options. From here you can enable SSH, set a username and password, configure the wireless LAN, and add locale settings. This will speed up your OS setup time, but all of these options can be done from the Raspberry Pi Configuration Tool later as well.

![Advanced Options](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/pi-imager-advanced-options.png)

Save these options (either for this session only, or to always use) and then click the **WRITE**. The process takes just a few minutes to format the microSD card and write the files, and maybe a minute or two more to verify them (you may have to enter your computer's username/password to continue).

![Finalizing Write](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/pi-imager-finalizing.png)

And that's it! Remove the microSD card from your computer when prompted, and insert it into your Raspberry Pi before booting it up to a fresh install of Raspberry Pi OS.