```bash
cd workspace
```

```bash
mkdir ssm-status-controller
```
```bash
cp -r raspberry_soft/app/data/certificates/ ~/workspace/ssm-status-controller/
cd ~/workspace/ssm-status-controller/
```
```bash
pip install paho-mqtt
```
```bash
vim ssm_controller.py
```


Paste this code in the file
```
import paho.mqtt.client as mqtt
import json
import os

ENDPOINT = "a3xxxx.iot.xxxx.amazonaws.com" #your IoT Core Endpoint
CLIENT_ID = "Thing name"
TOPIC = "control/Thing name"

def on_connect(client, userdata, flags, rc):
    print(f"Connected with result code {rc}")
    client.subscribe(TOPIC)
    print(f"Subscribed to topic: {TOPIC}")

def on_message(client, userdata, msg):
    print(f"Message received on topic {msg.topic}: {msg.payload.decode()}")
    
    try:
        payload = json.loads(msg.payload.decode())
        command = payload.get("message", "")
    except json.JSONDecodeError:
        command = msg.payload.decode()

    print(f"Received command: {command}")

    if command == "start-ssm":
        os.system('sudo systemctl start amazon-ssm-agent')
        print("SSM Agent started.")
    elif command == "stop-ssm":
        os.system('sudo systemctl stop amazon-ssm-agent')
        print("SSM Agent stopped.")
    else:
        print("Unknown command received.")

client = mqtt.Client(client_id=CLIENT_ID)
client.tls_set(ca_certs="certificates/rootCA.pem",
               certfile="certificates/certificate.pem.crt",
               keyfile="certificates/private.pem.key")

client.on_connect = on_connect
client.on_message = on_message

client.connect(ENDPOINT, 8883)
client.loop_forever()
```


Make a service file to run the script in background

```bash
sudo vim /etc/systemd/system/ssm_controller.service
```

Paste this in the file

```
[Unit]
Description=SSM MQTT Controller Service
After=network.target

[Service]
ExecStart=/usr/bin/python3 /home/raspberry/workspace/ssm-status-controller/ssm_controller.py
WorkingDirectory=/home/raspberry/workspace/ssm-status-controller/
StandardOutput=inherit
StandardError=inherit
Restart=always
User=raspberry
Group=raspberry

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable ssm_controller.service
sudo systemctl start ssm_controller.service
```
