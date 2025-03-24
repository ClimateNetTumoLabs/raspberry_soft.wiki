A simple MQTT-based controller to remotely start and stop the AWS Systems Manager (SSM) agent on your device.
---

## Prerequisites

- AWS IoT Core Endpoint and certificates
- Raspberry Pi (or a Linux-based system)


## Setup Instructions
1. Activate the virtual environment

```bash
cd ~/workspace/raspberry_soft/app/
source venv/bin/activate
```
2. Create the Project Directory

```bash
cd ~/workspace
mkdir ssm-status-controller
```
3. Copy the IoT Core Thing certificates into the project directory

```bash
cp -r ~/workspace/raspberry_soft/app/data/certificates/ ~/workspace/ssm-status-controller/
cd ~/workspace/ssm-status-controller/
```

4. Create the Project working file

```bash
vim ssm_controller.py
```

5. Paste this code in the file
> [!IMPORTANT]  
> Replace the `ENDPOINT` with your _`IoT Core endpoint`_ which you can find in [Domain Configurations](https://us-east-1.console.aws.amazon.com/iot/home?region=us-east-1#/domain-configuration-hub) and `CLIENT_ID` with device's _`Thing name`_

```python
import paho.mqtt.client as mqtt
import json
import os
from datetime import datetime

ENDPOINT = "a3xxxx-ats.iot.xxx.amazonaws.com" #Replace with your IoT Core Endpoint
CLIENT_ID = "xxx"                             #Replace with your IoT Core Thing name
TOPIC_DEVICE = f"control/{CLIENT_ID}"
TOPIC_ALL = "control/all"

def log(msg):
    print(f"[{datetime.now()}] [{CLIENT_ID}] {msg}")

def on_connect(client, userdata, flags, rc):
    client.subscribe(TOPIC_DEVICE)
    client.subscribe(TOPIC_ALL)

def on_message(client, userdata, msg):
    log(f"Message received on topic {msg.topic}: {msg.payload.decode()}")
    
    try:
        payload = json.loads(msg.payload.decode())
        command = payload.get("message", "")
    except json.JSONDecodeError:
        command = msg.payload.decode()

    log(f"Received command: {command}")

    if command == "start-ssm":
        os.system('sudo systemctl daemon-reload')
        os.system('sudo systemctl restart amazon-ssm-agent')
        log("SSM Agent restarted.")
    elif command == "stop-ssm":
        os.system('sudo systemctl stop amazon-ssm-agent')
        log("SSM Agent stopped.")
    else:
        log("Unknown command received.")

client = mqtt.Client(client_id=CLIENT_ID)
client.tls_set(ca_certs="certificates/rootCA.pem",
               certfile="certificates/certificate.pem.crt",
               keyfile="certificates/private.pem.key")

client.on_connect = on_connect
client.on_message = on_message

client.connect(ENDPOINT, 8883)
client.loop_forever()
```

6. Make a service file to run the script in background

```bash
sudo vim /etc/systemd/system/ssm_controller.service
```

7. Paste this in the file

```service
[Unit]
Description=SSM MQTT Controller Service
After=network.target

[Service]
ExecStart=/home/raspberry/workspace/raspberry_soft/app/venv/bin/python3 /home/raspberry/workspace/ssm-status-controller/ssm_controller.py
WorkingDirectory=/home/raspberry/workspace/ssm-status-controller/
Restart=always
RestartSec=5
User=raspberry
Group=raspberry

[Install]
WantedBy=multi-user.target
```

8. Enable and Start the service file
```bash
sudo systemctl enable ssm_controller.service
sudo systemctl start ssm_controller.service
```

9. Disable the amazon agent so it won't start on boot
```bash
sudo systemctl disable amazon-ssm-agent.service
```

## Publishing a message to device
1. Navigate to [IoT Core](https://us-east-1.console.aws.amazon.com/iot/home?region=us-east-1#/home) Service in your AWS Account
> <img width="859" alt="Screenshot 2025-03-14 at 19 13 07" src="https://github.com/user-attachments/assets/2788a39e-7324-4ac4-b43f-3b55b61e4dce" />


2. Go to `MQTT test client` In the Left Sidebar under Test
> <img width="260" alt="Screenshot 2025-03-14 at 19 13 32" src="https://github.com/user-attachments/assets/3b91c4a5-ee09-4eb2-b3e1-9b19035771bd" />

3. *  Go to `Publish to a topic`.
   *  Write the `TOPIC_DEVICE` from `ssm_controller.py` if you want to publish to specific device and `TOPIC_ALL` for publishing to all devices.
   *  Replace the default message with `start-ssm` if you want to activate the ssm agent, and `stop-ssm` to stop it.
      
> <img width="1015" alt="Screenshot 2025-03-14 at 19 14 18" src="https://github.com/user-attachments/assets/1234a001-b17d-4335-898d-565ce1b7b47f" />
