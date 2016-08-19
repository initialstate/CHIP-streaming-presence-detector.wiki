Usually if you're planning on running a script for a long time on a device that you're SSH'd into, you would add things like **nohup** and **&** to your run-the-script command. I tried both of these and a couple variations but my script was always "stopped" when I disconnected from the C.H.I.P.

In order to fix this (and really this was something that I intended to do eventually), I set up the script to run every time the C.H.I.P. booted up.

You can usually do this simply using [crontab](http://www.adminschoice.com/crontab-quick-reference), but it didn't seem to work on the first try. So instead, I created a service and used [systemd](https://www.freedesktop.org/wiki/Software/systemd/) to run that service at boot.

I'll walk you through the steps here.

* First we need to create the service file inside of the systemd directory. I named mine "presence.service":

```console
nano /etc/systemd/system/presence.service
```

* Populate this file with where to find your file and extra "instructions". If your presence.py file is in the C.H.I.P.'s home directory, then the path is the same as what I have here. The settings under [Unit] are trying to tell the C.H.I.P. not to run the service till after the network is online, however it only seems to wait until the network service has started (hence the 60 second wait in our presence.py script). Save and exit:
```
[Unit]
Description=start presence.py to check for presence
Wants=network-online.target
After=network-online.target
After=multi-user.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/bin/python /home/chip/presence.py

[Install]
WantedBy=multi-user.target
```

* Enable the service:
```console
sudo systemctl enable /etc/systemd/system/presence.service
```

* You can check if the service is at least streaming with:
```console
sudo service presence start
```

> Note: You won't see any of the debug output you did when running the script manually. Check Initial State to see if any new events have come in! You could even set up your script to stream the debug info instead of print it, but that would be a lot of events!

* And you can check the status of the process with:
```console
sudo service presence status -l
```

Reboot your C.H.I.P. and see if it's working!

Now that that's all done, you can think of cool things to trigger whenever a presence is sensed and just edit the presence.py file!

[<< Part 3: Your Personal Dashboard](Part-3.-Your-Personal-Dashboard) - [Part 4: (Bonus) Text Alerts >>](Part-4.-(Bonus)-Text-Alerts)