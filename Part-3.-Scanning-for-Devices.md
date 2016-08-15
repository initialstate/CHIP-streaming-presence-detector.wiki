I decided to use a tool called [arp-scan](https://www.blackmoreops.com/2015/12/31/use-arp-scan-to-find-hidden-devices-in-your-network/) to look for devices on my network. Arp-scan is an Address Resolution Protocol packet scanner that shows every active IPv4 device on your local internet.

To install arp-scan, enter:

```console
sudo apt-get install arp-scan
```

Once it's installed, you can test arp-scan by running:

```console
sudo arp-scan -l
```

You should see a list of devices and corresponding MAC addresses run down the screen (it could take a little while to load if on a large network). 

So we can see connected devices! But we want to know when a particular device is connected, which means we need to know that device's MAC address. I decided that my phone was the best device to use to detect my presence, so I looked up how to get it's address.

## On an iPhone
* Go to Settings
* -> General
* -> About
* Scroll down until you see "Wi-Fi Address"

## On an Android phone
* Go to Menu
* -> Settings
* -> About Tablet
* -> Status
* Scroll down until you see "Wi-Fi MAC Address"


***

The series of 12 letters and numbers separated by colons is the phone's MAC address.



[<< Part 3: Presence Detection](Part-3.-Presence-Detection) - [Part 3: Initial State >>](Part-3.-Initial-State)