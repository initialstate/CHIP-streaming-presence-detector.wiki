The entire reason the C.H.I.P. is awesome is it's built-in WiFi, so let's get connected!

[PICTURE]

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





