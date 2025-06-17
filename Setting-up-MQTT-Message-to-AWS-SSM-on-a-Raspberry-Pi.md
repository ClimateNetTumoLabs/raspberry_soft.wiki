A simple MQTT-based controller to remotely start and stop the AWS Systems Manager (SSM) agent on your device.
---

## Prerequisites

- AWS IoT Core Endpoint and certificates
- Raspberry Pi (or a Linux-based system)

## Setup Instructions
Setup is under this [link](https://github.com/ClimateNetTumoLabs/ssm_status_controller/wiki/Installation-of-this-repository)

## Alternative message sending
1. Navigate to [IoT Core](https://us-east-1.console.aws.amazon.com/iot/home?region=us-east-1#/home) Service in your AWS Account
> <img width="859" alt="Screenshot 2025-03-14 at 19 13 07" src="https://github.com/user-attachments/assets/2788a39e-7324-4ac4-b43f-3b55b61e4dce" />


2. Go to `MQTT test client` In the Left Sidebar under Test
> <img width="260" alt="Screenshot 2025-03-14 at 19 13 32" src="https://github.com/user-attachments/assets/3b91c4a5-ee09-4eb2-b3e1-9b19035771bd" />

3. *  Go to `Publish to a topic`.
   *  Write the `TOPIC_DEVICE` from `ssm_controller.py` if you want to publish to specific device and `TOPIC_ALL` for publishing to all devices.
   *  Replace the default message with `start-ssm` if you want to activate the ssm agent, and `stop-ssm` to stop it.
      
> <img width="1015" alt="Screenshot 2025-03-14 at 19 14 18" src="https://github.com/user-attachments/assets/1234a001-b17d-4335-898d-565ce1b7b47f" />
