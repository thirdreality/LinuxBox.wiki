# 1、How to fast install Home-Assistant-core on the LinuxBox

Here is the official document of how to install home assistant core on the Linux platform: [install-home-assistant-core-document](https://www.home-assistant.io/installation/linux#install-home-assistant-core)

Thirdreality dev team supply a new way to install home assistant core in 4-5 minutes.

## 1、prepare a new empty USB Stick,  format it to fat32.

<img width="200" src="https://github.com/user-attachments/assets/e30f57c6-5bda-4ff2-8ddd-ec3b9be408d5" />


## 2、copy 5 deb files into the USB Stick.

The deb file is made by the ThirdReality dev team. 

You can download the deb file from [LinuxBox-Installer](https://github.com/thirdreality/LinuxBox-Installer)


<img width="400" src="https://github.com/user-attachments/assets/24c034fc-f047-4de0-897a-d221f064f9df" />


put them into the Folder **R3Install**

<img width="400" src="https://github.com/user-attachments/assets/b098ad90-d6fb-4907-8b28-3683e11b66ef" />




## 3、insert the USB Stick on the LinuxBox, waiting for the LED turn to green blink

<img width="400" src="https://github.com/user-attachments/assets/e1844f1b-61bc-4b98-bc8d-1ed9411f84e7" />


## 4、When the led's color turn to back, the install procedure is finished.

If the LinuxBox connect to WIFI AP, the homeassistant will start automatically.
Normally, You can connect to the LinuxBox to WIFI AP, and start homeassistant manually.


You can connect the LinuxBox by the open source mobile application:  [LinuxBox Finder App](https://github.com/thirdreality/LinuxBox_Finder)

<img width="300" src="https://github.com/user-attachments/assets/49b4a8db-d89b-4339-97c0-91660248bab2" />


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

More information please refer to homeassistant official pages: [OnBoarding](https://www.home-assistant.io/getting-started/onboarding/)


# 2、How to fast install OpenHab on the LinuxBox

To be continue ...


