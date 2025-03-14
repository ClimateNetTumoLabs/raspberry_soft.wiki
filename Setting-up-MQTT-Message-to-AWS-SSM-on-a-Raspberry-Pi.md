A simple MQTT-based controller to remotely start and stop the AWS Systems Manager (SSM) agent on your device.
---

## Prerequisites

- AWS IoT Core Endpoint and certificates
- Raspberry Pi (or a Linux-based system)


## Setup Instructions

### 1. Create the Project Directory

```bash
cd ~/workspace
mkdir ssm-status-controller
```
### 2. Copy the IoT Core Thing certificates into the project directory

```bash
cp -r ~/workspace/raspberry_soft/app/data/certificates/ ~/workspace/ssm-status-controller/
cd ~/workspace/ssm-status-controller/
```
### 3. Install the `paho-mqtt`

```bash
pip install paho-mqtt
```

### 4. Create the Project working file

```bash
vim ssm_controller.py
```

### 5. Paste this code in the file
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
    log(f"Connected with result code {rc}")
    client.subscribe(TOPIC_DEVICE)
    client.subscribe(TOPIC_ALL)
    log(f"Subscribed to topics: {TOPIC_DEVICE}, {TOPIC_ALL}")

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

### 6. Make a service file to run the script in background

```bash
sudo vim /etc/systemd/system/ssm_controller.service
```

### 7. Paste this in the file

```service
[Unit]
Description=SSM MQTT Controller Service
After=network.target

[Service]
ExecStart=/usr/bin/python3 /home/raspberry/workspace/ssm-status-controller/ssm_controller.py
WorkingDirectory=/home/raspberry/workspace/ssm-status-controller/
StandardOutput=inherit
StandardError=inherit
Restart=always
RestartSec=5
User=raspberry
Group=raspberry

[Install]
WantedBy=multi-user.target
```

### 8. Enable and Start the service file
```bash
sudo systemctl enable ssm_controller.service
sudo systemctl start ssm_controller.service
```
