This README provides instructions for setting up and running your Raspberry Soft application. Please follow these steps carefully for the initial setup.

## Initial Setup
```bash 
sudo apt update
sudo apt install vim
```

1. Create a workspace directory in `/home/raspberry/`:
    ```bash
    mkdir /home/raspberry/workspace
    cd /home/raspberry/workspace
    ```

2. Clone the repository:
    ```bash
    git clone https://github.com/ClimateNetTumoLabs/raspberry_soft.git
    cd raspberry_soft
    ```

3. Navigate to the `app` directory:
    ```bash
    cd app
    ```

4. Rename `.env_template` in `raspberry_soft/app` to `.env` and fill in the correct values and set the correct value for `DEVICE_ID`.
   ```bash 
   mv .env_template .env
   ```
5. Change mqtt topic in `config.py`.
6. Update or add your WiFi credentials (SSID, password) in the file `raspberry_soft/ServiceFiles/InternetCheckConnect/inet_check_connect.py`.


7. The certificates (certificate.pem.crt, private.pem.key, public.pem.key, rootCA.pem) were created during the creation of the IoT Core 
   Thing in the AWS IoT Core.

   You can copy the certificates folder from the corresponding machine into the `/home/raspberry/workspace/raspberry_soft/app/data/certificates/` directory using the 
   command.
   ```bash
   scp -r <folder_path>/certificates/  <username>@<IP>:/home/raspberry/workspace/raspberry_soft/app/data/
   ```

8. Run the installation script in raspberry_soft with sudo privilege :

    ```bash
    cd ..
    chmod +x install.sh
    sudo ./install.sh
    ```

9. Reboot the system:
    ```bash
    sudo reboot
    ```
10. For testing the functionality of the device, you can run the `testing.py` program. First, activate the virtual environment located in `raspberry_soft/app/venv`.

    ```bash
    source venv/bin/activate
    python testing.py
    ```

11. After successful testing, you can start the main program, which will run continuously and start automatically on Raspberry Pi boot.

    Start the service file `ProgramAutoRun`:
    ```bash
    sudo systemctl start ProgramAutoRun.service
    ```