> [!IMPORTANT] 
> Make sure to step in this guide after configuring the imager in Raspberry Pi.

Now we’re gonna find the device in network.

1. Put SD card in your Raspberry Pi, connect to power source and wait for 5 minutes.
2. Make sure your computer is connected to the same network that you configured in the Raspberry Pi Imager.
3. After that, let's find your Raspberry Pi's IP address using a network scanning tool `arp-scan`.
4. Installing arp-scan on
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

5. After the installation, run:
```bash
sudo arp-scan --localnet
```

Your Raspberry Pi will appear in this format
```
<IP address>	<MAC address>	Raspberry Pi Foundation
```
6. If you haven't found your Raspberry Pi in your local network, reconfigure the Imager settings and double-check that you've entered the SSID and password correctly or connect Raspberry Pi to a monitor using HDMI cable and get the IP address from there.

But if you have, copy the IP address and run the command:
```bash
ssh <username>@<IP address>
```

Congratulations, now you are connected to Raspberry Pi. It's time to set up the app. Instructions are [here](https://github.com/ClimateNetTumoLabs/raspberry_soft/wiki/Raspberry-Soft-Application-Setup-Guide)