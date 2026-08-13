# 1、How to fast install Home-Assistant-core on the LinuxBox

Here is the official document of how to install home assistant core on the Linux platform: [install-home-assistant-core-document](https://www.home-assistant.io/installation/linux#install-home-assistant-core)

Thirdreality dev team supply a new way to install home assistant core in 8-10 minutes.

## 1.1、prepare a new empty USB Stick,  format it to fat32.

<img width="200" src="https://github.com/user-attachments/assets/e30f57c6-5bda-4ff2-8ddd-ec3b9be408d5" />


## 1.2、copy 5 deb files into the USB Stick.

The deb file is made by the ThirdReality dev team. 

You can download the deb file from [LinuxBox-Installer](https://github.com/thirdreality/LinuxBox-Installer)

- python3_3.13.11.deb(3.13.11) [Download python3](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/python3_3.13.11.deb)
- hacore-config_2025.10.0.deb [Download hacore-config](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/hacore-config_2025.10.0.deb)
- hacore_2025.12.0.deb [Download hacore](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/hacore_2025.12.0.deb)
- otbr-agent_2025.08.25.deb [Download otbr-agent](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.6.7/otbr-agent_2025.08.25.deb)
- zigbee-mqtt_2.7.0-rc.deb [Download zigbee-mqtt](https://github.com/thirdreality/LinuxBox-Installer/releases/download/2025.12.0/zigbee-mqtt_2.7.0-rc.deb)  

*(Note: May be updated in future versions)*
<br>


put them into the Folder **R3Install**

<img width="400" src="https://github.com/user-attachments/assets/b098ad90-d6fb-4907-8b28-3683e11b66ef" />




## 1.3、insert the USB Stick on the LinuxBox, waiting for the LED turn to green blink

<img width="400" src="https://github.com/user-attachments/assets/e1844f1b-61bc-4b98-bc8d-1ed9411f84e7" />


## 1.4、When the LED's color turns to black, the install procedure is finished.

You can connect the LinuxBox to WIFI by 3R-Installer.app: [How-to-connect-the-Linuxbox-to-WIFI](https://github.com/thirdreality/LinuxBox/wiki/How-to-connect-the-Linuxbox-to-WIFI)

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/89ee81ab-2a33-4bbf-aa02-bd07726ce365" />

> ⚠️ Note: If USB software installation and WiFi setup are done sequentially, it is recommended to reboot the device.


***


Or by a terminal command:

`nmcli device wifi connect <SSID> password <PSK>`

Then start the services:
```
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
> If you are using a USB Debug board for direct connection, no username or password is required. These credentials are only needed when connecting via SSH remote login.

More information please refer to homeassistant official pages: [OnBoarding](https://www.home-assistant.io/getting-started/onboarding/)


# 2. How to Add a Zigbee Device to LinuxBox

There are two main ways to support the Zigbee protocol in Home Assistant:

- ZHA method
- Zigbee2MQTT method

There are also two main approaches to adding Zigbee devices:

- Using a web browser (WebView)
- Using the Home Assistant App

## 2.1 ZHA Method
### 2.1.1 Using a Web Browser
- Ensure the LinuxBox is connected to the network and you know the Zigbee device's IP address.
- Enter `http://<ip_address>:8123` in your browser to access Home Assistant.
- On the Home Assistant homepage, click `Setting → Device & Service → Add Integration`, type "zha" in the Select brand dialog, and then add the Zigbee device.
- Follow the instructions for your specific Zigbee device to complete the pairing process on the device itself.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/cbf5ba93-80a4-4328-8c3c-0e0c34fcedc0" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1d81dcb7-2c1b-4bda-b524-c085697557ea" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/750fddd0-d293-41fb-af30-cd18e6ba7737" />

### 2.1.2 Using the Home Assistant App
- The app can automatically discover Home Assistant IP addresses on the local network.
- If you have previously connected to another Home Assistant, it is recommended to delete the old configuration before adding a new one.
- In the app, click the `the top left menu icon → Setting → Device & Service → Add Integration`, type "zha" in the Select brand dialog, and add the Zigbee device.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/8844e4b6-0d06-4703-bf08-65ef05ad867f" />
<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/85037b7b-4960-495d-ae8c-5bebd04794e8" />
<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/85c62d56-cc27-41ff-a51d-a23ac28558f8" />

- Follow the instructions for your specific Zigbee device to complete the pairing process on the device itself.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/9452c87b-e96a-4412-b8f9-128f1a47e833" />



## 2.2 Zigbee2MQTT Method
### 2.2.1 Using a Web Browser
Before operating Zigbee devices, make sure the LinuxBox is connected to the network and you know the Zigbee device's IP address.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bb827049-053f-4c47-90a5-a686a3ae7c30" />

### 2.2.2 Using the Home Assistant App
Unlike the web browser method, the app can automatically discover Home Assistant IP addresses on the local network.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/9dddb62b-a8a4-480d-a6da-2ccd083e57f4" />


# 3. How to Add a Matter over WiFi Device to LinuxBox
Currently, Matter over WiFi devices can be added via the Home Assistant App.

## 3.1 Add via Home Assistant App
- The app can automatically discover Home Assistant IP addresses on the local network.
- If you have previously connected to another Home Assistant, it is recommended to delete the old configuration before adding a new one.
- In the app, go to `the top left menu icon → Setting → Device & Service → Add Integration → Add Matter device → "No, it's new" `

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/e8748f94-4f97-448f-b9c0-ff216b80ae85" />

- According to the Matter device’s instructions, put the device into pairing mode.
- Choose "Open Camera here" or "Setup without QR code" to add the Matter device’s QR code or manual code.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/6bb227d1-7f2e-4c30-9ead-dc43b819fb84" />

- Follow the app prompts to complete device addition.

## 3.2 Tricks: Add Matter on WiFi Device via WebView
> ⚠️This is not a standard method and may not work for all Matter devices. If adding fails, you can retry once. If it fails again, you should use the Home Assistant App.
- Make sure the LinuxBox is connected to the network and you know its IP address.
- In your browser, enter `http://<ip_address>:5580` to access the Python Matter Server.
- In the Python Matter Server, click the "Commission node" button.
- In the dialog, click "Commission new WiFi device".
- For the first operation, you need to enter the SSID and password of the WiFi where the LinuxBox is located.
<img width="360" alt="image" src="https://github.com/user-attachments/assets/0ac44805-f0d9-4dfb-9089-9318adc96862" />

- According to the Matter device’s instructions, put the device into pairing mode.
- Enter the Matter device’s manual code and click "Commission".
<img width="230" alt="image" src="https://github.com/user-attachments/assets/ef3d3f03-2716-4423-988e-6a3bcda4e64b" />

- Wait for the commissioning to complete.


# 4. How to Add a Matter on Thread Device to LinuxBox
Note: Adding Matter on Thread devices is relatively complex. The operations in the Companion App on Android phones are especially important—do not skip them!

## 4.1 Add via Home Assistant App

- The app can automatically discover Home Assistant IP addresses on the local network.
- If you have previously connected to another Home Assistant, it is recommended to delete the old configuration before adding a new one.
- For Android phones, in the app, go to `the top left menu icon → Companion App → Troubleshooting → Sync Thread credentials`, and complete the sync.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/4b577a80-1ffd-42d2-bc97-c33f6317bd39" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/2b64a674-fcda-48b7-b6ec-ac512a784fe4" />

<br>

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/5f077feb-d69a-4b19-8ac4-72e69bd9e018" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/2d733aca-14cd-4b7f-bad1-4523b972258c" />


- In the app, go to `the top left menu icon → Setting → Device & Service → Add Integration → Add Matter device → "No, it's new" `

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/e8748f94-4f97-448f-b9c0-ff216b80ae85" />

- Before proceeding, it is recommended to follow the Matter device’s instructions to put it into pairing mode.
- Choose "Open Camera here" or "Setup without QR code" to add the Matter device’s QR code or manual code.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/6bb227d1-7f2e-4c30-9ead-dc43b819fb84" />

- Follow the app prompts to complete device addition.



## 4.2 Tricks: Add Matter on Thread Device via WebView
> ⚠️This is not a standard method and may not work for all Matter devices. If adding fails, you can retry once. If it fails again, you should use the Home Assistant App. If possible, contact the Matter device manufacturer for technical support.


- Make sure the LinuxBox is connected to the network and you know its IP address.
- In your browser, enter `http://<ip_address>:8123` to access Home Assistant.
- In the app, go to `the top left menu → Setting → Device & Service → Thread → CONFIGURE → Click the exclamation mark on "Preferred network" ` → `COPY` the string next to "Active dataset TLVs:" for later use.
<img width="360" alt="image" src="https://github.com/user-attachments/assets/8e3e746b-ba4e-41cf-8479-1b8e3ce71b00" />

or Use command on the target Device:
```
ot-ctl dataset active -x
```
- In your browser, enter `http://<ip_address>:5580` to access the Python Matter Server.
- In the Python Matter Server, click the "Commission node" button.
- In the dialog, click "Commission new Thread device".
- For the first operation, you need to `PASTE` the current Thread dataset of the LinuxBox and click "Set Thread Dataset".

<img width="240" alt="image" src="https://github.com/user-attachments/assets/d91f28d0-d5d9-4433-a04d-4615c63bb84e" />

- According to the Matter device’s instructions, put the device into pairing mode.
- Enter the Matter device’s manual code and click "Commission".
<img width="240" alt="image" src="https://github.com/user-attachments/assets/2d437c32-850e-4a46-9eef-4d202fca76ab" />

- Wait for the commissioning to complete.



