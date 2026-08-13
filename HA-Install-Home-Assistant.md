# How to Install Home Assistant on LinuxBox

Here is the official document for installing Home Assistant Core on Linux: [install-home-assistant-core-document](https://www.home-assistant.io/installation/linux#install-home-assistant-core)

The ThirdReality dev team provides a faster way to install Home Assistant Core in 8–10 minutes via USB.

## Step 1: Prepare a USB Stick

Format an empty USB stick to FAT32.

<img width="200" src="https://github.com/user-attachments/assets/e30f57c6-5bda-4ff2-8ddd-ec3b9be408d5" />

## Step 2: Copy the deb files to the USB Stick

The deb files are built by the ThirdReality dev team. Download them from [LinuxBox-Installer](https://github.com/thirdreality/LinuxBox-Installer):

- python3_3.13.11.deb [Download](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/python3_3.13.11.deb)
- hacore-config_2025.10.0.deb [Download](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/hacore-config_2025.10.0.deb)
- hacore_2025.12.0.deb [Download](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/hacore_2025.12.0.deb)
- otbr-agent_2025.08.25.deb [Download](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.6.7/otbr-agent_2025.08.25.deb)
- zigbee-mqtt_2.7.0-rc.deb [Download](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/zigbee-mqtt_2.7.0-rc.deb)

*(Note: Versions may be updated in the future.)*

Put them into the folder **R3Install** on the USB stick.

<img width="400" src="https://github.com/user-attachments/assets/b098ad90-d6fb-4907-8b28-3683e11b66ef" />

## Step 3: Insert the USB Stick

Insert the USB stick into LinuxBox. Wait for the LED to turn to green blinking.

<img width="400" src="https://github.com/user-attachments/assets/e1844f1b-61bc-4b98-bc8d-1ed9411f84e7" />

## Step 4: Wait for Installation to Complete

When the LED turns to black (off), the installation is finished.

> ⚠️ Note: If USB software installation and WiFi setup are done sequentially, it is recommended to reboot the device.

## Step 5: Connect to WiFi and Start Services

Connect the LinuxBox to WiFi using the 3R-Installer app: [How to connect LinuxBox to WiFi](https://github.com/thirdreality/LinuxBox/wiki/How-to-connect-the-Linuxbox-to-WIFI)

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/89ee81ab-2a33-4bbf-aa02-bd07726ce365" />

Or via terminal command:

```bash
nmcli device wifi connect <SSID> password <PSK>
```

Then start the services:

```bash
systemctl start home-assistant.service
systemctl start matter-server.service
```

<img width="400" src="https://github.com/user-attachments/assets/ceea250c-2c96-4368-add4-4c697513defe" />
<br>
<img width="400" src="https://github.com/user-attachments/assets/cdb50478-aa8e-424b-8994-c72589a2ae4b" />

> Note: The default credentials are:
> - **Username:** `root`
> - **Password:** `shushi16888`
>
> These credentials are only needed when connecting via SSH. If using a USB Debug board, no login is required.

For more information, refer to the Home Assistant official pages: [Onboarding](https://www.home-assistant.io/getting-started/onboarding/)
