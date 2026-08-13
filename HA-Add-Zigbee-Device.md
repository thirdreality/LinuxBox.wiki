# How to Add a Zigbee Device to LinuxBox

There are two main ways to support the Zigbee protocol in Home Assistant:

- **ZHA** (Zigbee Home Automation) — built-in integration
- **Zigbee2MQTT** — external service via MQTT

There are also two main approaches to adding devices:

- Using a web browser
- Using the Home Assistant App

## ZHA Method

### Using a Web Browser

1. Ensure the LinuxBox is connected to the network and you know its IP address.
2. Enter `http://<ip_address>:8123` in your browser to access Home Assistant.
3. Go to `Settings → Devices & Services → Add Integration`, type "zha", and add the Zigbee device.
4. Follow the instructions for your specific Zigbee device to complete pairing.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/cbf5ba93-80a4-4328-8c3c-0e0c34fcedc0" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1d81dcb7-2c1b-4bda-b524-c085697557ea" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/750fddd0-d293-41fb-af30-cd18e6ba7737" />

### Using the Home Assistant App

1. The app can automatically discover Home Assistant on the local network.
2. If you have previously connected to another HA instance, delete the old configuration first.
3. In the app, tap `Menu → Settings → Devices & Services → Add Integration`, type "zha", and add the device.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/8844e4b6-0d06-4703-bf08-65ef05ad867f" />
<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/85037b7b-4960-495d-ae8c-5bebd04794e8" />
<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/85c62d56-cc27-41ff-a51d-a23ac28558f8" />

4. Follow the instructions for your specific Zigbee device to complete pairing.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/9452c87b-e96a-4412-b8f9-128f1a47e833" />

## Zigbee2MQTT Method

### Using a Web Browser

Make sure the LinuxBox is connected to the network and you know its IP address.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bb827049-053f-4c47-90a5-a686a3ae7c30" />

### Using the Home Assistant App

Unlike the web browser method, the app can automatically discover Home Assistant on the local network.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/9dddb62b-a8a4-480d-a6da-2ccd083e57f4" />
