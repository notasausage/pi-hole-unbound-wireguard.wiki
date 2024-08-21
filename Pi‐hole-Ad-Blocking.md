[Pi-hole](https://pi-hole.net/) provides ad-blocking at the network level, meaning you not only stop ads from making it to any of the devices on your network, but you also block the unnecessary network requests for those ads and thus reduce bandwidth usage. Pi-hole pairs nicely with a VPN (Virtual Private Network) so that you can connect remotely and still take advantage of ad-blocking from anywhere outside your network.

## Running the Pi-hole Installer

![Pi-hole Dashboard](https://github.com/notasausage/pi-hole-unbound-wireguard/blob/new-wiki/screenshots/pi-hole-dashboard.png)

First, you'll need to run the [Pi-hole one-step automated install](https://github.com/pi-hole/pi-hole/#one-step-automated-install):

```shell
sudo curl -sSL https://install.pi-hole.net | bash
```

**Note**: If you see the error “Script called with non-root privileges” during setup, you can download the install script and run it as root instead. Do this by downloading the script:

```shell
wget -O basic-install.sh https://install.pi-hole.net
```

and then run the installer as root:

```shell
sudo bash basic-install.sh
```

### Calibrating the Network Interface

Pi-hole setup will reiterate that this service needs to be run with a **static IP address**, which we covered earlier during the Raspberry Pi OS setup process. On the next screen, be sure to select `Yes` as long as the IP address shown matches the static IP you setup earlier. Pi-hole will then point out possible conflicts, which should not be an issue here.

### Upstream DNS Provider

Select any **Upstream DNS Provider** you'd like, though be aware that this guide will walk you through setting up and using your own Unbound DNS server later, so it shouldn't matter which one you choose here.

### Blocklists

Pi-hole relies on third party lists in order to block ads. You can include the one listed here as well.

### Admin Web Interface

If you want to install the Web Interface for Pi-hole (and `lighthttpd` to serve it), select `Yes` here. Typically you'd want to do this in order to keep an eye on network traffic and blocked queries (and to make additional configuration changes) in a web browser. The next prompt will remind you that a Web Server is required for this feature, which you'll need Pi-hole to install as well.

### Query Logging

Next you'll be prompted to log queries and what [privacy level](https://docs.pi-hole.net/ftldns/privacylevels/) you want for FTL (Faster Than Light). If this is your personal home network, you'll likely want to select `Show everything`.


_During setup, select **OK** for the first few screens, then select either `eth0` for ethernet (wired) or `wlan0` for wireless (wifi) on the **Choose An Interface** screen. Next, select any **Upstream DNS Provider** since we’ll be using our own Unbound server later. Choose any **Block Lists** you want to use, or leave them all checked by default. Choose both IPv4 and IPv6 on the **Select Protocols** screen. Use the current network settings on the next screen, assuming you gave your Raspberry Pi a static IP address earlier. Then decide if you want to install the Web Interface for Pi-hole (and `lighthttpd` to serve it), which you'll typically want to keep an eye on your traffic and blocked queries (and to make additional configuration changes) in a web browser._

### Finish Setup

You should now be kicked back to the console and setup will finish its installation. Pi-hole will then present an Installation Complete screen which includes your IP addresses (IPv4 and IPv6), the URL to your Pi-hole web interface, and the Admin login password. Your fresh install of the Pi-hole DNS service will now be running!

## Using Pi-hole’s Web Interface

After Pi-hole’s setup is complete, you should see the default Web Interface password on the console. You can change the password using:

```shell
pihole -a -p xxxxxxx
```

Where `xxxxxxx` is the new password you want to set.

Now you can access the Pi-hole Web Interface in your browser by going to `http://raspberrypi.local/admin` (if your device supports mDNS) or `http://192.168.x.x/admin`, where `192.168.x.x` is the static IP of your Raspberry Pi (you can also use <http://pi.hole/admin> once you point your router to use Pi-hole as your DNS service in the next step).

Go to the Admin page and enter the new password you set for the Web Interface, checking the “Remember me for 7 days” checkbox before logging in. You won’t see much on the Dashboard yet since nothing on your network is using Pi-hole, but that should change momentarily.

![Pi-hole Login](https://github.com/notasausage/pi-hole-unbound-wireguard/blob/new-wiki/screenshots/pi-hole-login.png)

## Use Pi-hole as Your DNS Server

Even though Pi-hole is running in the background of your Raspberry Pi, we haven't directed any network traffic to it yet, so it's not actually doing anything useful.

### Testing the Pi-hole Server

To make sure Pi-hole is working, you can set a single device to use it as its DNS service for testing purposes. A phone is probably the easiest option in case you need to adjust settings from your computer or tablet. On iOS, go to the Settings app and tap `Wi-fi`, then tap the info icon next to your network to adjust its settings.

<img src="https://github.com/notasausage/pi-hole-unbound-wireguard/blob/new-wiki/screenshots/ios-wifi-settings.png" width="320" alt="iOS Wi-fi Settings">

Scroll down to DNS and tap `Configure DNS`. Switch it from Automatic to Manual, then add your Raspberry Pi's static IP address.

<img src="https://github.com/notasausage/pi-hole-unbound-wireguard/blob/new-wiki/screenshots/ios-configure-dns.png" width="320" alt="Configure DNS on iOS">

Lastly, remove the previous IP address listed (likely your network router's IP, which is handling DNS resolution for you automatically) so that your Pi-hole installation handles all DNS traffic for this device.

<img src="https://github.com/notasausage/pi-hole-unbound-wireguard/blob/new-wiki/screenshots/buzzfeed.png" width="320" alt="Buzzfeed">

Save your settings and then visit a website like Buzzfeed (or any other ad-ridden site) to see if any ads show up. You may see placeholder blocks on the page, but no ads should appear from this device.

### Sending All Network Traffic to Pi-hole

When you're ready, you can point your network’s router to Pi-hole to force (almost) every device on your network to use it as your DNS service. Most routers have a setting for Primary and Secondary DNS, and you'll want to point the Primary DNS Server to the static IP address of your Raspberry Pi (`192.168.x.x`) and the Secondary DNS Server to a 3rd party DNS service like Google (8.8.8.8) or Cloudflare (1.1.1.1) in case your Pi-hole server goes down for some reason and you don’t want to lose all connectivity to the outside world (like when you're fiddling around with your Raspberry Pi in the upcoming steps).

Restart your router and watch as the Pi-hole Dashboard (now available on your internal network at <http://pi.hole/admin>) fills up with blocked queries!

**Note**: If at any point your Raspberry Pi loses its connection with the outside world and you want to set a temporary DNS server to resolve it, run:

```shell
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
```

to temporarily set the device's DNS server to Google until you can figure out what you did. This will reset on reboot.