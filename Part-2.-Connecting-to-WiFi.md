<img src="https://cloud.githubusercontent.com/assets/10930201/17674145/fa4b4aea-62e9-11e6-97e1-c06248e9428f.JPG" align=left width=250>



The entire reason the C.H.I.P. is awesome is it's built-in WiFi, so let's get connected!

First, connect the C.H.I.P. to your laptop with the USB cable. Communicating with the C.H.I.P. differs between Windows and Mac:



## Mac

* Open Terminal (or your console of choice) - Applications > Utilities > Terminal
* Find the address of your USB port. This should output something like "tty.usbmodem1411":
```console
cd /dev
ls -ltr /dev/*usb*
```
* Open a serial connection to the C.H.I.P. from the USB port _using the address you just found_:

```console
screen /dev/tty.usbmodem1***
```

* The C.H.I.P.'s username and password are both "chip", so enter that when prompted. You should see ```chip@chip:~$``` appear. Scroll down past the Windows section to continue!

> Note: Enter Ctrl+A followed by Ctrl+\ to quit this connection

## Windows

* Open device manager
* Find the address of your USB port under "Ports". Find "PI USB to Serial" and note the COM number (like COM4).
* Open putty, choose "Serial" connection
* Using the number from before, open serial line = COM#
* The C.H.I.P.'s username and password are both "chip", so enter that when prompted. You should see ```chip@chip:~$``` appear.

## Set Network Preferences

Adding your WiFi network info to the C.H.I.P. is super easy:

```console
sudo nano /etc/network/interfaces
```

> If you get prompted for a password, remember, it's always "chip"!

You should see a file with nothing but comments. At the bottom of the file add:

```console
auto wlan0
iface wlan0 inet dhcp
    wpa-ssid YourWiFiSSID
    wpa-psk YourWiFiPassword
```

Save and exit with **Ctl-x** and **y**. Now reboot the C.H.I.P. for the settings to update:

```console
sudo reboot
```

Once the C.H.I.P. reboots (which is pretty quickly), connect to it again using the same steps as before. We want to a) make sure we actually have an internet connection and b) figure out the IP address so we can [SSH](https://en.wikipedia.org/wiki/Secure_Shell) in.

When you're connected, check your internet connections with:

```console
sudo ifconfig
```

> Note: At first I thought that the C.H.I.P. didn't run commands like ifconfig because running without sudo gave an error message sounding like it wasn't installed - so always try sudo if something doesn't work!

You'll see a lot of output, but look for **wlan0**. You need to see two different series of numbers - one is the local address and the other (which should start with 10) is the address we want:

```console
wlan0     Link encap:Ethernet  HWaddr cc:79:cf:21:c8:eb
          inet addr:10.10.7.192  Bcast:10.10.7.255  Mask:255.255.252.0
          inet6 addr: fe80::ce79:cfff:fe21:c8eb/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:199 errors:0 dropped:0 overruns:0 frame:0
          TX packets:74 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:45570 (44.5 KiB)  TX bytes:12253 (11.9 KiB)
```

Write or copy that number down somewhere because you're going to need it.

> If you don't see a number, then you might not have an internet connection. You can test to make sure your SSID and password work by entering them in the following line: ```sudo nmcli d wifi connect WIFISSID password WIFIPW ifname wlan0```

Shutdown the C.H.I.P. so that you can unplug it from your laptop. This can be done by either pressing and holding the button on the C.H.I.P. for ~10 seconds or by entering:

```console
sudo shutdown -h now
```

Plug your power supply into your outlet of choice and then plug it into your C.H.I.P. Using either [the terminal](https://mediatemple.net/community/products/dv/204405144/using-ssh-in-terminal.app-(mac-os-x)) or [PUTTY](https://mediatemple.net/community/products/dv/204404604/using-ssh-in-putty-), establish an SSH connection with the C.H.I.P. using the IP address you just wrote down _or_ you can try setting up [zero configuration networking](http://docs.getchip.com/chip.html#zero-configuration-networking) and use chip.local:

```console
ssh chip@IPADDRESS
```

```console
ssh chip@chip.local
```

> Note: If you receive a permissions error, you may need to use sudo. Be cautious though - this is your laptop's password, not the C.H.I.P.'s! You should always pay careful attention when using sudo. On something like the C.H.I.P. it's not such a big deal, but on your personal or work laptop it could be!

Once you're in it'll look the same as when you connected through the USB cable. Now we're ready to start the fun stuff!

[<< Part 2: Setting up the CHIP](Part-2.-Setting-up-the-CHIP) - [Part 3: Presence Detection >>](Part-3.-Presence-Detection)

