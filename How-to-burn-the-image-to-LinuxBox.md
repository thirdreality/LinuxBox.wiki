# 1. Preparation

## 1.1 Software: USB Burning tool


* Download and extract the file [Aml_Burn_Tool.zip](https://github.com/thirdreality/HA-Box/releases/download/Assets/Aml_Burn_Tool.zip) 
* If this is your first time using the tool, click on **Setup_Aml_Burn_Tool_V3.1.0.exe** to install necessary drivers.
* Next, navigate to the v2 folder and run Aml_Burn_Tool.exe.


<br>
<img width="400" src="https://github.com/user-attachments/assets/01ce3036-5112-47eb-b95e-5a301412fa4a" />

<br>
<br>
<img width="400" alt="4368c63836c626d6132a6575918a2d9" src="https://github.com/user-attachments/assets/d198bfad-da61-4aa3-8022-bd2131bf60b1" />


<br>
<br>

<**Optional**> If you are a developer, we recommend downloading [MobaXterm](https://mobaxterm.mobatek.net/) 

<br>

<img width="400" alt="image" src="https://github.com/user-attachments/assets/13b780d0-8cfc-447c-99d1-72b7ec2aeca9" />

<br>

## 1.2 Hardware

### a) LinuxBox

<img width="400" alt="1743479545628" src="https://github.com/user-attachments/assets/12cd4c07-c403-4d73-973a-800fcc215a91" />


### b) USB Devkit

<img width="400" alt="1743479096162" src="https://github.com/user-attachments/assets/8e9d9d35-4024-4d70-ab44-f8a0bfb8637d" />
<br>
<img width="400" alt="1743479165272" src="https://github.com/user-attachments/assets/760e36a1-0042-4224-85aa-59ebdfd72ad7" />

### c) USB burning cable

<img width="400" src="https://github.com/user-attachments/assets/f51e7015-2fb7-4d11-9524-bf884213aae3" />

### d) pin


<img width="400" src="https://github.com/user-attachments/assets/f30df891-c3e3-4bd4-a59d-555d84b0688e" />


## 1.3 Firmware image

You can check the document to compile the firmware: [How-to-Compile-firmware](https://github.com/thirdreality/LinuxBox/wiki/How-to-Compile-firmware)

Or consult the support team for the images.

Here is a pre-compiled image. If you don't have time to compile the image yourself and don't mind if it's slightly outdated, you can give it a try: 

- [linuxbox-image-5.10.247.v1.14.01.21.img](https://assets.3reality.com/product/hubv3/Armbian_22.11.0-trunk_Trhubv3_bookworm_current_5.10.247.v1.14.01.21.img)
- [linuxbox-image-6.6.120_v2.14.01.50.img](https://assets.3reality.com/product/hubv3/thirdreality_hubv3_armbian_24.11_bookworm_6.6.120_v2.14.01.50.burn.img.zip)

# 2. Burning the image to LinuxBox

2.1 Start the "USB burning tools" and import the downloaded image.


<img width="400" src="https://github.com/user-attachments/assets/1f81d8e5-a22b-4026-aa04-242d439599d8" />


2.2 Connect the LinuxBox to "USB burning tools".


<img width="400" src="https://github.com/user-attachments/assets/3604ebc2-a576-4c46-96a1-d9ea69c84319" />


2.3 When the LinuxBox connected to the "USB burning tools", Press the "Start" button to download image to LinuxBox.


<img width="400" alt="4368c63836c626d6132a6575918a2d9" src="https://github.com/user-attachments/assets/915d959e-3857-4868-a4ed-088bace91c03" />


2.4 Wait the application for finish the operation:

<img width="400" alt="372acd1cb106d1ed63adfdb16bdf881" src="https://github.com/user-attachments/assets/e7197b0b-dd8c-4384-9646-49d71852b0c7" />


2.5 Disconnect the "USB burning cable", and press the reset button on "USB Devkit" to reboot the LinuxBox.

<img width="400" src="https://github.com/user-attachments/assets/0efa6449-5372-49e5-99c8-9311ed6ac877" />

# 3. Flash the zigbee & thread board

In general, LinuxBox devices are shipped with the zigbee & thread firmware pre-installed, so users `do not need` to worry about flashing this themselves.<br>

This section simply provides a flashing reference, in case developers need to quickly re-flash the zigbee & thread firmware when using other custom images.
<br>
for more information, please refer to:  

[How to flash the zigbee&thread board](https://github.com/thirdreality/LinuxBox/wiki/How-to-flash-the-zigbee-thread-board)
