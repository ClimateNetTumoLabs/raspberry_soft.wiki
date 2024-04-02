This README provides instructions for setting up and running your Raspberry Soft application. Please follow these steps carefully for the initial setup.

## Initial Setup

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

3. Navigate to the `AllInOne` directory:
    ```bash
    cd AllInOne
    ```

4. Edit the `config.py` file in the `raspberry_soft/AllInOne` directory and set the correct value for `DEVICE_ID`.

5. Rename `config.py.template` in `raspberry_soft/AllInOne/Data` to `config.py` and fill in the correct values.

6. Copy the certificates (certificate.pem.crt, private.pem.key, public.pem.key, rootCA.pem) from AWS IoT Core, which were created during the creation of the IoT Core Thing, into the `raspberry_soft/AllInOne/Data/MQTT_Sender/` directory.

7. Run the installation script in raspberry_soft with sudo privilege:
    ```bash
    chmod +x install.sh
    sudo ./install.sh
    ```

8. Update or add your WiFi credentials (SSID, password) in the file `/home/raspberry/scripts/InetCheckConnect.py` with sudo privilege.

9. For testing the functionality of the device, you can run the `testing.py` program. First, activate the virtual environment located in `raspberry_soft/AllInOne/venv`.

    ```bash
    source venv/bin/activate
    python testing.py
    ```

10. After successful testing, you can start the main program, which will run continuously and start automatically on Raspberry Pi boot.

    Start the service file `ProgramAutoRun`:
    ```bash
    sudo systemctl start ProgramAutoRun.service
    ```