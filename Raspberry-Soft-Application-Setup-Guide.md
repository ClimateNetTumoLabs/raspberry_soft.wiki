Follow these steps carefully for the initial setup of your Raspberry Soft application.

## Initial Setup

**Important:**
- Ensure that the username for your Raspberry Pi is set to `raspberry`.
- The last tested and stable version for this application is Raspberry Pi OS (Legacy, 32-bit) Debian Bullseye. You can download it from [this link](https://downloads.raspberrypi.com/raspios_oldstable_armhf/images/raspios_oldstable_armhf-2024-03-12/).

1. **Install `vim` on your Raspberry Pi:**
   ```bash 
   sudo apt update
   sudo apt install vim
   ```

2. **Edit the `/boot/config.txt` file:**
   ```bash
   sudo vim /boot/config.txt
   ```
   Add the following line at the end of the file:
   ```bash
   dtoverlay=pi3-miniuart-bt
   ```

3. **Enable the serial port:**
   ```bash
   sudo raspi-config
   ```
   Navigate to `Interface Options`, then `Serial Port`. Configure the settings as follows:
   - When prompted "Would you like a login shell to be accessible over serial?", select `No`.
   - When prompted "Would you like the serial port hardware to be enabled?", select `Yes`.
   - Select `OK` and `Finish`. **Do not reboot** at this stage.

4. **Create a workspace directory:**
    ```bash
    mkdir /home/raspberry/workspace
    cd /home/raspberry/workspace
    ```

5. **Clone the repository:**
    ```bash
    git clone https://github.com/ClimateNetTumoLabs/raspberry_soft.git
    cd raspberry_soft
    ```

6. **Navigate to the `app` directory:**
    ```bash
    cd app
    ```

7. **Configure the environment variables:**
   Copy `.env_template` to `.env` and update the values, including the
 `DEVICE_ID` and `MQTT_BROKER_ENDPOINT`
   ```bash 
   cp .env_template .env
   vim .env
   ```

8. **Update the MQTT topic in `config.py`:**
   ```bash
   vim config.py
   ```
   If necessary, change the MQTT topic. The default values are:
   - For a working device: `/raspberry/devices`
   - For testing purposes: `/raspberry/test`


9. **Add your WiFi credentials:**
   Update the SSID and password in `inet_check_connect.py`.
   ```bash
   cd ../ServiceFiles/InternetCheckConnect/
   vim inet_check_connect.py
   ```

10. **Copy the AWS IoT Core certificates:**
    Copy the certificate files (`certificate.pem.crt`, `private.pem.key`, `public.pem.key`, `rootCA.pem`) into the `/home/raspberry/workspace/raspberry_soft/app/data/certificates/` directory:
   If you have not created certificates, follow this [link](https://github.com/ClimateNetTumoLabs/raspberry_soft/wiki/Creating-IoT-Core-Thing)
   
```bash
   scp -r <folder_path>/certificates/ <username>@<IP>:/home/raspberry/workspace/raspberry_soft/app/data/
   ```

11. **Run the installation script:**
    Ensure you are not connected via SSH, and run the installation script with `sudo`:
    ```bash
    cd /home/raspberry/workspace/raspberry_soft/
    chmod +x install.sh
    sudo ./install.sh
    ```

12. **Reboot the system:**
    ```bash
    sudo reboot
    ```

13. **Test the functionality of the device:**
    Activate the virtual environment and run the `testing.py` program:
    ```bash
    cd /home/raspberry/workspace/raspberry_soft/app/
    source venv/bin/activate
    python testing.py
    ```

14. **Start the main program:**
    Enable and start the `ProgramAutoRun` service, which will run continuously and start automatically on boot:
    ```bash
    sudo systemctl enable ProgramAutoRun.service
    sudo systemctl start ProgramAutoRun.service
    ```

---