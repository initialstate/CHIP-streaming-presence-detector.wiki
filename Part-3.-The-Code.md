Time for the fun part.

You can find the presence.py script here: [https://github.com/initialstate/CHIP-streaming-presence-detector/blob/master/presence.py](https://github.com/initialstate/CHIP-streaming-presence-detector/blob/master/presence.py)

I'm going to go over it briefly so you know what's happening!

First we import important packages:
```python
import subprocess
from time import sleep
from threading import Thread
from ISStreamer.Streamer import Streamer
```

"subprocess" allows us to make calls like we would in the command line from the script. "time" is so that we can wait between actions. "threading" is necessary because we are looking for more than one device. [Threads](https://docs.python.org/2/library/threading.html#thread-objects) are basically separated pieces of code that can run at the exact same time as other threads. "Streamer" is the Initial State streamer that let's us send data to a web-based dashboard.

Next we do some initializing:
```python
# Edit these for how many people/devices you want to track
occupant = ["Rachel","Josh"]
# MAC addresses for our phones
address = ["6c:xx:xx:xx:xx:xx","18:xx:xx:xx:xx:xx"]

# Sleep for a minute to wait for internet connection
sleep(60)

# Initialize the Initial State streamer
# Be sure to add your unique access key
streamer = Streamer(bucket_name=":homes:Who's Home?", bucket_key="chip_home", access_key="YOUR_ACCESS_KEY")

# Some arrays to help minimize streaming and account for devices
# disappearing from the network when asleep
firstRun = [1,1]
presentSent = [0,0]
notPresentSent = [0,0]
counter = [0,0]
```

In my use case, I wanted to know when my husband or I were home, so I have an array with our names. The address array contains the corresponding MAC addresses for our phones. If you want to add more than 2 devices, simply add more values to both arrays.

We sleep for a minute before trying to initialize the Initial State streamer because we'll want to run this script when the C.H.I.P. boots up and need to wait for an internet connection. Then we can create a stream with visible bucket name ":homes:Who's Home?", hidden bucket key "chip_home", and unique access key.

> Be sure to replace YOUR_ACCESS_KEY with your Initial State access key!

Because we a) don't want to stream a ton of messages constantly if a device's presence hasn't changed and b) want to wait a reasonable amount of time before declaring a device absent since some phone's disappear when their screen goes black, we create some arrays to handle when something should be streamed.

Now for the meat of our code:
```python
# Function that checks for device presence
def whosHome(i):
	try:
		# Loop through checking for devices and counting if they're not present
		while True:
			# Assign list of devices on the network to "output"
			output = subprocess.check_output("sudo arp-scan -l", shell=True)
			# If a listed device address is present print and stream
			if address[i] in output:
				print(occupant[i] + "'s device is connected to your network")
				if presentSent[i] == 0:
					# Stream that device is present
					streamer.log(occupant[i],":house_with_garden:")
					streamer.flush()
					print(occupant[i] + " present streamed")
					# Reset counters so another stream isn't sent if the device
					# is still present
					presentSent[i] = 1
					notPresentSent[i] = 0
					counter[i] = 0
				else:
					# If a stream's already been sent, just wait for 5 minutes
					counter[i] = 0
					sleep(300)
```

The function "whosHome()" is where we check for the device and steam if it's present or not. On line 31, we use arp-scan like before and look for the device address. If it's there, the following if statement is called. We check to see if "device present" has been streamed and either wait 5 minutes if it has or stream it!

```python
# If a listed device address is not present, print and stream
			else:
				print(occupant[i] + "'s device is not present")
				# Only consider a device offline if it's counter has reached 30
				# This is the same as 15 minutes passing
				if counter[i] == 30 or firstRun[i] == 1:
					firstRun[i] = 0
					if notPresentSent[i] == 0:
						# Stream that device is not present
						streamer.log(occupant[i],":no_entry_sign::house_with_garden:")
						streamer.flush()
						print(occupant[i] + " not present streamed")
						# Reset counters so another stream isn't sent if the device
						# is still present
						notPresentSent[i] = 1
						presentSent[i] = 0
						counter[i] = 0
					else:
						# If a stream's already been sent, wait 30 seconds
						counter[i] = 0
						sleep(30)
				# Count how many 30 second intervals have happened since the device 
				# disappeared from the network
				else:
					counter[i] = counter[i] + 1
					print(occupant[i] + "'s counter at " + str(counter[i]))
					sleep(30)
```

If the device's address isn't present, the else statement is called. Like above, we check to see if "device not present" has been streamed, but only if the device hasn't shown up on the network in a 15 minute period. This way your device will hopefully be picked up even if it's been sleeping for a little bit.

```python
	# Return on a Keyboard Interrupt
	except KeyboardInterrupt:
		return

# Start the thread
# It will start as many threads as there are values in the occupant array
for i in range(len(occupant)):
	t = Thread(target=whosHome, args=(i,))
	t.start()
```

Because we have multiple devices, we create a thread for each one here. Since threads are almost completely separate from the main script, the keyboard exception is placed inside of the thread function.

Now run the script with:
```console
sudo python presence.py
```

Watch what prints to the terminal to make sure your devices are being detected and that streaming is working. Head over to Initial State to checkout your streams!

[<< Part 3: Initial State](Part-3.-Initial-State) - [Part 3: Your Personal Dashboard >>](Part-3.-Your-Personal-Dashboard)