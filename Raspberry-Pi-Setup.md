# Initial Setup of Raspberry Pi OS Lite

Once you've completed the Raspberry Pi OS Installation and inserted the microSD card into the Raspberry Pi, hook up the keyboard (and network cable if you're setting it up wired instead of wireless) before plugging in the power cable, which will immediately start booting the tiny computer for the first time.

**Note**: If you setup a hostname and enabled SSH in the OS Customisations during installation, you can skip the use of a keyboard, mouse, or monitor and simply SSH into your Raspberry Pi from another computer to continue.

To login to your freshly baked Raspberry Pi, use the default username/password pair of `pi` and `raspberry` (or the username/password combination you set in Raspberry Pi Imager's OS Customisations). Steps to to change your password (and optionally, your username) will be covered later, but it's best to take care of that during the OS installation.

## Configuring SSH

Enabling SSH on the Raspberry Pi allows us to login from any device on the network, thus no longer requiring the keyboard, HDMI cable, and screen. You'll need to know the IP address of your Raspberry Pi to continue.

### Setting Up a Static IP Address

First, we need the IP address and MAC address of the Raspberry Pi. It's highly recommended that you set up a static IP address on your network for your Raspberry Pi so that you can easily SSH into it, and later, point other services directly to it.

To get the current IP address of your Raspberry Pi, run:

```shell
ifconfig
```

And you'll see some output that should include both `eth0` details and `wlan0` details. The former is your ethernet (wired) network interface, while the latter is your wireless (wifi) network interface. Depending on how you'll be connecting your Raspberry Pi to your network, you'll need to focus on one or the other.

If your Raspberry Pi is wired into your network via an ethernet cable, take a look at the `eth0` interface and find the following line:

```text
inet 192.168.x.x netmask 255.255.255.0 broadcast 192.168.x.255
```

Where `192.168.x.x` is the IP address of the Raspberry Pi. If you see a line that starts with `inet6`, then your device is configured to use IPv6 as well:

```text
inet6 feXX::XXXX:XXX:XXXX:XXXX prefixlen 64 scopeid 0x20<link>
```

The Raspberry Pi's MAC address is just below the `inet` line(s):

```text
ether ab:cd:ef:12:34:gh txqueuelen 1000 (Ethernet)
```

Where `ab:cd:ef:12:34:gh` would be the unique MAC address of the `eth0` interface on this Raspberry Pi. In order to force your network's router to give the Raspberry Pi a static IP address (the same IP every time it connects), you can either modify the DHCP configuration file on the Raspberry Pi directly or edit the settings of your router and add an IP Reservation. If you choose the former method, add this to your Pi's `/etc/dhcpcd.conf` file:

```text
Description: Raspberry Pi
Reserve Address By: MAC Address
MAC Address: ab:cd:ef:12:34:gh
IPv4 Address: 192.168.x.x
```

<img src="https://github.com/notasausage/pi-hole-unbound-wireguard/blob/new-wiki/screenshots/eero-ip-reservation.png" width="400" alt="Eero IP Reservation">

If you're using an Eero Pro wireless mesh network, you can setup an IPv4 reservation instead, which is rather straightforward. In the Eero app, go to `Settings -> Network Settings -> Reservations & port forwarding`. If you `Add a reservation`, you can find your Raspberry Pi in the list of devices on your network, tap on it, and choose a custom IP address. If you don't see your Raspberry Pi in the list of devices, you can add it manually using the MAC address found via the `ifconfig` command above.

### Enabling SSH on the Raspberry Pi

**Note**: You can skip this step if you enabled SSH in Raspberry Pi Imager's advanced settings. Just restart your Pi with `sudo reboot` and continue with setup by [verifying SSH is working correctly](#verify-you-can-ssh-into-the-raspberry-pi).

Next, open the Raspberry Pi OS Configuration Tool:

```shell
sudo raspi-config
```

![Raspberry Pi Software Configuration Tool](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/raspbian-configuration-tool.png)

Under the **Interfacing Options** group, go to **SSH** and enable it.

![Raspberry Pi Software Configuration Tool](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/raspbian-enable-ssh.png)

You should be prompted to restart your Raspberry Pi. If you aren't, exit the Configuration Tool and type:

```shell
sudo reboot
```

**Note**: On reboot, if you notice any failures and end up in "Emergency Mode", make sure you've disconnected any Bluetooth USB modules (like the one I use for a Bluetooth mouse during installation). There seems to be [an issue around these modules](https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=208966) which causes errors during bootup. After login, under "Emergency Mode", type `systemctl default` or `exit` to reboot into "Default Mode."

##### Verify You Can SSH into the Raspberry Pi

Now that you've enabled SSH on the Raspberry Pi and given it a static IP address, you should be able to do all of the following setup from another device by connecting via SSH.

On your system's console (in my case, the Terminal app on macOS) type:

```shell
ssh pi@192.168.x.x
```

Where `pi` is the username you've chosen for your Raspberry Pi and `192.168.x.x` is the static IP address you just set up. If your system supports [mDNS](https://en.wikipedia.org/wiki/Multicast_DNS) (Macs do by default), you should be able to use `raspberrypi.local` (or whatever hostname you chose in Raspberry Pi Imager's advanced settings) [in place of your IP address](https://www.raspberrypi.org/documentation/remote-access/ip-address.md):

```shell
ssh pi@raspberrypi.local
```

Then type the default password of `raspberry` (or your custom password) to login. You should now be greeted with the Raspbian console.

**Note**: If you get an error that says the host identification has changed, you’ll need to remove the old entry (the one with the same static IP address) from your `hosts` file first (on a Mac, that file is `~/.ssh/known_hosts`), then try again.

##### Change Your Password

Using default passwords is obviously not a great idea, so if you haven't set a different username and/or password in the OS Customisation step ahead of time, your first task after you SSH into your newly setup Raspberry Pi should be to change the password using:

```shell
passwd
```

Enter your current password (`raspberry` is the default) and then type and retype a new password.

**Optional: Change pi Username**

If you'd rather not stick with the default username of `pi`, changing your Raspbian username is unfortunately not as easy as you'd think, which is why it's recommended to choose a custom username/password combination using Raspberry Pi Imager. Since you're currently logged in as user `pi` and you can't change the username of the current user, you have to get creative with how you go about this. You could create a new user, logout of the `pi` user, login as the new user, and then as root you can change the username of `pi` and its home directory. But now you have a second user.

You can also follow along with [these instructions on adding a temporary user and using it to change pi's username](https://askubuntu.com/a/34075), but I can't vouch for this method and you're better off choosing a different username with Raspberry Pi Imager.

## Optional: Additional Raspberry Pi OS Configuration

There are some additional steps you may want to take upon setting up a Raspberry Pi. 

![Raspberry Pi Localisation Options](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/set-country-before-use.png)

On the console, the following message calls for some configuration:

```shell
Wi-Fi is currently blocked by rfkill.
Use raspi-config to set the country before use.
```

To adjust locale and other settings, open the Configuration Tool via your SSH session:

```shell
sudo raspi-config
```

![Raspberry Pi Localisation Options](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/raspbian-localisation-options.png)

Under `Localisation Options`, select the `Locale` option and add `en-us.UTF-8` (or whatever you're located) to your selected locales, then select it as the default locale (*do not* remove the default `en-gb.UTF-8` as it seems to cause issues). Then update your Raspberry Pi's timezone, also under **Localisation Options**. You can also change the **Hostname** to something other than `raspberrypi` under **Network Options** (if you haven't already with Raspberry Pi Imager).

## Update Raspberry Pi OS and Packages

Once you've got everything up and running, you'll want to [update all the Raspberry Pi OS packages and upgrade any that need it](https://www.raspberrypi.org/documentation/raspbian/updating.md) using [APT (Advanced Packaging Tool)](https://wiki.debian.org/Apt) by running:

```shell
sudo apt update
```

to update packages and then:

```shell
sudo apt-get upgrade -y
```

to upgrade any packages you have installed to their latest versions. This may take a while, so you may want to go grab a coffee, beer, or whiskey.

**Note**: If at any point during an `apt update` your package cache file is corrupted, remove your apt lists and refresh them using:

```shell
sudo rm -r /var/lib/apt/lists/
sudo mkdir -p /var/lib/apt/lists/partial
sudo apt-get update
```