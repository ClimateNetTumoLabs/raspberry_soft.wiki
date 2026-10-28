Follow these steps carefully for the initial setup of your Raspberry Soft application.

## Initial Setup

> [!NOTE]
> Make sure you've already configured the [initial setup](https://github.com/ClimateNetTumoLabs/raspberry_soft/wiki/Imager-Configuration).  
> This guide assumes that Raspberry PI's username is set to `raspberry`, if you've set a custom username and hostname, make sure to use those.

1. **Install `vim` on your Raspberry Pi:**
   ```bash 
   sudo apt update
   sudo apt install vim
   ```
2. **Create a workspace directory:**
    ```bash
    mkdir /home/raspberry/workspace
    cd /home/raspberry/workspace
    ```

3. **Clone the repository:**
    ```bash
    git clone https://github.com/ClimateNetTumoLabs/raspberry_soft.git
    cd raspberry_soft/app
    ```
4. **Configure the environment variables:**
   Copy `env_template` to `.env` and update the values, including the `DEVICE_ID`, `MQTT_TOPIC` and `MQTT_BROKER_ENDPOINT`
   ```bash 
   cp env_template .env
   vim .env
   ```

   Also set `MQTT_ACK_TOPIC`. This is how the device knows its data actually made it into the database, instead of just trusting that sending it worked. You get this value from whoever generated your device's certificates — it's issued together with them, specifically for this device.

5. **Add your Wi-Fi credentials:**
   Update the SSID and password in `config.py`.
   ```bash
   vim config.py
   ```

> [!IMPORTANT]
> Next step should be done in your LOCAL computer's terminal.
6. **Copy the AWS IoT Core certificates from your LOCAL computer to Raspberry Pi:**  
    Copy the certificate files (`certificate.pem.crt`, `private.pem.key`, `public.pem.key`, `rootCA.pem`) into the `/home/raspberry/workspace/raspberry_soft/app/data/utils/` directory:   
If you have not created certificates, follow this [link](https://github.com/ClimateNetTumoLabs/raspberry_soft/wiki/Creating-IoT-Core-Thing)
   
   ```bash
   scp -r <folder_path>/certificates/ <username>@<IP>:/home/raspberry/workspace/raspberry_soft/app/utils/
   ```

7. **Run the installation script:**
   Run the installation script with `sudo` privilage:
   ```bash
   cd /home/raspberry/workspace/raspberry_soft/
   chmod +x install.sh
   sudo ./install.sh
   ```

8. **Reboot the system:**
   ```bash
   sudo reboot
   ```
9. **Wait for a minute and ssh into Raspberry Pi again:**
   ```bash
   ssh <username>@<IP Address>
   ```
10. **Test the functionality of the device:**
    Combine the sensors, pcb, fully make the device, activate the virtual environment and run the `testing.py` program:
    ```bash
    cd /home/raspberry/workspace/raspberry_soft/app/
    source venv/bin/activate
    python testing.py
    ```

---

> [!NOTE]
> To get UV values from the API, set `LATITUDE` and `LONGITUDE` in `.env` to your station's coordinates. Leaving them blank just means UV is reported as unavailable.
>

> [!important]
> Stations should run the tag, not the branch, with this command
`git fetch --tags && git checkout v1.0.0`
>
---
### After this guide, if you want to install AWS SSM on your device, navigate [here](https://github.com/ClimateNetTumoLabs/raspberry_soft/wiki/Setting-up-the-AWS-Systems-Manager-Agent-on-a-Raspberry-Pi)