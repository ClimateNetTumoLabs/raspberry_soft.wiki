> [!IMPORTANT] 
> Make sure to step in this guide after configuring the imager in Raspberry Pi.

Now we’re gonna find the device in network.

1. Put SD card in your Raspberry Pi, connect to power source and wait for 5 minutes.
2. Make sure your computer is connected to the same network that you configured in the Raspberry Pi Imager.
3. Now let's find your Raspberry Pi's IP address. 

---
### Method 1: Find Raspberry Pi IP using hostname

You can find your Raspberry Pi’s IP address by pinging its hostname on your local network. Replace hostname with your Raspberry Pi’s hostname.  
Run:
```bash
ping <hostname>.local
```

When the command runs, you will see output like:
```bash
PING raspberrypi.local (192.168.1.23): 56 data bytes
```
The number in parentheses is your Raspberry Pi’s IP address.

For different operating systems
* macOS / Linux
  * Works automatically (mDNS supported)
  * Just run the command
* Windows
  * Works on most modern systems (Windows 10/11)
  * If it doesn’t:
    * Install Bonjour (via iTunes) or enable mDNS support

How to stop ping

The ping command keeps running continuously.

To stop it, press:
```bash
Ctrl + C
```

### If hostname is not found

If you get an error like:

```bash
cannot resolve hostname
could not find host
```

Try the following:

* Make sure Raspberry Pi is powered on and connected to the same network
* Check the hostname on the Raspberry Pi (if you have access)

Wait a bit after boot
Check that mDNS is supported on your system
* macOS/Linux → already supported
* Windows → may require Bonjour

### Method 2: Network scanning tool arp-scan.
1. Installing arp-scan on
Linux:
Debian/Ubuntu-based systems:
```bash
sudo apt update
sudo apt install arp-scan
```
Red Hat/CentOS-based systems:
```bash
sudo yum install arp-scan
```
Fedora:
```bash
sudo dnf install arp-scan
```
MacOS:
```bash
brew install arp-scan
```
If you don't have brew installed, check out [Homebrew](https://brew.sh/).  
2. Find your network interface.  
Before running arp-scan, you need to know which network interface you are using.  
* macOS / Linux

```bash
ifconfig
```
Look for an active interface:

en0 (Wi-Fi on macOS)  
wlan0 (Wi-Fi on Linux)  
eth0 (Ethernet)  

* Windows (WSL or similar tools)

```bash
ipconfig
```

Look for your active adapter (Wi-Fi or Ethernet)

Step 2: Scan the network

Run:
```bash
arp-scan --interface=en0 --localnet
```

Replace en0 with your actual interface.

Your Raspberry Pi will appear in this format
```
<IP address>	<MAC address>	Raspberry Pi Foundation
```
3. If you haven't found your Raspberry Pi in your local network, reconfigure the Imager settings and double-check that you've entered the SSID and password correctly or connect Raspberry Pi to a monitor using HDMI cable and get the IP address from there.

But if you have, copy the IP address and run the command:
```bash
ssh <username>@<IP address>
```

Congratulations, now you are connected to Raspberry Pi. It's time to set up the app. Instructions are [here](https://github.com/ClimateNetTumoLabs/raspberry_soft/wiki/Raspberry-Soft-Application-Setup-Guide)