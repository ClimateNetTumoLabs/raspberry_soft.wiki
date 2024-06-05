This README provides instructions for setting up and running your Raspberry Soft application. Please follow these steps carefully for the initial setup.

## Initial Setup
1. Install vim in your raspberry pi
   ```bash 
   sudo apt update
   sudo apt install vim
   ```
2. Enter the `/boot/config.txt`.
   ```bash
   sudo vim /boot/config.txt
   ```
   And add `dtoverlay=pi3-miniuart-bt` in the end of file.

3. Enable serial port in raspberry pi config.
   ```bash
   sudo raspi-config
   ```
   Select `Interface options`, `Serial Port`
   * Would you like a login shell to be accessible over serial?
   Select `No`
   *  Would you like the serial port hardware to be enabled? 
   Select `Yes`
   * Select `OK`, `Finish` and DO NOT reboot.

4. Create a workspace directory in `/home/raspberry/`:
    ```bash
    mkdir /home/raspberry/workspace
    cd /home/raspberry/workspace
    ```

5. Clone the repository:
    ```bash
    git clone https://github.com/ClimateNetTumoLabs/raspberry_soft.git
    cd raspberry_soft
    ```

6. Navigate to the `app` directory:
    ```bash
    cd app
    ```

7. Rename `.env_template` in `raspberry_soft/app` to `.env` and fill in the correct values and set the correct value for `DEVICE_ID`.
   ```bash 
   mv .env_template .env
   vim .env
   ```
8. Change mqtt topic in `config.py`.

9. Update or add your WiFi credentials (SSID, password) in the file `raspberry_soft/ServiceFiles/InternetCheckConnect/inet_check_connect.py`.
   ```bash
   cd ..
   vim ServiceFiles/InternetCheckConnect/inet_check_connect.py
   ```


10. The certificates (certificate.pem.crt, private.pem.key, public.pem.key, rootCA.pem) were created during the creation of the IoT Core Thing in the AWS IoT Core.

   You can copy the certificates folder from your local machine into the `/home/raspberry/workspace/raspberry_soft/app/data/certificates/` directory using the command.
   ```bash
   scp -r <folder_path>/certificates/  <username>@<IP>:/home/raspberry/workspace/raspberry_soft/app/data/
   ```

11. Run the installation script not from ssh connection in raspberry_soft with sudo privilege :

    ```bash
    cd ..
    chmod +x install.sh
    sudo ./install.sh
    ```

12. Reboot the system:
    ```bash
    sudo reboot
    ```
13. For testing the functionality of the device, you can run the `testing.py` program. First, activate the virtual environment located in `raspberry_soft/app/venv`.

    ```bash
    source venv/bin/activate
    python testing.py
    ```

14. After successful testing, you can start the main program, which will run continuously and start automatically on Raspberry Pi boot.

    Start the service file `ProgramAutoRun`:
    ```bash
    sudo systemctl enable ProgramAutoRun.service
    sudo systemctl start ProgramAutoRun.service
    ```