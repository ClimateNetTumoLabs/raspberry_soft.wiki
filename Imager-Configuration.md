First, you need to download the Raspberry Pi Imager. Choose the version that matches your operating system:

> [Download for Windows](https://downloads.raspberrypi.com/imager/imager_latest.exe) (button)
> [Download for MacOS](https://downloads.raspberrypi.com/imager/imager_latest.dmg) (button)
> [Download for Ubuntu](https://downloads.raspberrypi.com/imager/imager_latest_amd64.AppImage) (button)

After downloading, follow the on-screen instructions to complete the setup.

1. Put your SD card into the adapter and connect to your computer.
2. Open the RPI Imager and start configurations.
3. Select `Raspberry Pi 3` as your device.
4. Select `Raspberry Pi OS (Legacy, 32-bit)` from the available operating systems.
5. As storage select the SD card that you've connected to your computer.
6. Set the preferable `hostname` or keep the default as `raspberry`.
7. In localisation tab choose your Capital City, timezone, and keep the keyboard layout `us`.
8. Set the preferable username or keep the default as `raspberry`. Password is not required, but setting it will be secure.
9. Enter your `SSID` and `password` to configure your Wi-Fi connection.
10. Enable the SSH connection by checking the corresponding box. Set Authentication mechanism `Use password authentication`.
11. Some operating systems now show the Customisation > Raspberry Pi Connect tab. You don’t need that.
12. Select **Write**, then **I understand, erase and write**.
13. Imager begins writing your image to the storage media. This can take a few minutes; grab a cup of coffee while you wait.
14. After writing the image, Imager verifies that the image is correctly written. We recommend that you **complete** the verification step. However, if you want to cancel verification, select Skip verification.
14. After the image is written and verified, Imager shows the Done tab. Select Finish to exit Imager.

Congratulations, you configured Imager in your Raspberry Pi.

If you’re getting any difficulties use the [official documentation](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system).

---
Now let's find your Raspberry Pi's IP address with this [documentation](https://github.com/ClimateNetTumoLabs/raspberry_soft/wiki/Raspberry-Scan)

