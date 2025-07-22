
# How to Connect LinuxBox to Wi-Fi (No Ethernet Port)

Problem: LinuxBox has no Ethernet port. How do you connect it to a network?  

## 1. Overview: Wi-Fi Setup with 3R-Install.app

Use the ​​3R-Install.app​​ (available for Android/iOS) to configure LinuxBox’s Wi-Fi settings.
- Download links:
  - [Android(Google Play)](https://play.google.com/store/search?q=3r-installer&c=apps)
  - [IOS(App Store)](https://apps.apple.com/us/app/3r-installer/id6464381752)


## 2. Step-by-Step Setup Guide

### Step 1: Install 3R-Install.app
Download and install the app from your device’s app store.  

### Step 2: Put LinuxBox into Pairing Mode

- Automatic Entry: If LinuxBox is unconfigured, it will enter pairing mode automatically (yellow LED blinks slowly).  
- Manual Entry: Press the device button twice to force pairing mode.  

<img width="240" alt="image" src="https://github.com/user-attachments/assets/67c50820-b855-4f84-a83b-233fc7a2552c" />

(Yellow LED = Pairing Mode)  

### Step 3: Launch 3R-Install.app

- Enable Bluetooth on your phone.  
- Open the app and wait for it to detect LinuxBox (device name: 3RHUB-XXX).  


<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/4d0a65f1-a6ec-4724-b497-e4891ddf6da8" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/1be04881-844e-44fc-ad4a-5267bb9b73e9" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/ff400362-aa89-48fb-ab44-4b838ae63a31" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/cb339416-5604-4c49-bba3-f1ff80bf547d" />

### Step 4: Configure Wi-Fi

- 1. Enter the Wi-Fi password.  
- 2. Tap 'Continue' to push the configuration to LinuxBox.  

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/be0dedc4-e4cd-4dff-904a-e1fb99435ca7" />


### Step 5: Verify Connection

- LinuxBox will attempt to connect (yellow LED blinks quickly during setup).  
- Success: Blue LED turns solid on (or shows a new status).  
- Failure: Yellow LED continues blinking fast (or shows a new status, see FAQ for troubleshooting). 


<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/2a43b71b-55cd-4547-9c25-3979d0964817" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/89ee81ab-2a33-4bbf-aa02-bd07726ce365" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/e64f41a3-aced-4725-92d1-cc4a3fc75ada" />

> Tip: Keep your phone close to LinuxBox to avoid Bluetooth interference. If setup fails, retry after LinuxBox exits fast-blinking mode or restart the device.  


## 3. Frequently Asked Questions (FAQ)

**Q1: Why can't Bluetooth find the LinuxBox device?**  
A1: Make sure the device is in pairing mode (yellow LED slow blinking). If not, restart or press the button twice. Ensure Bluetooth is enabled and the app has Bluetooth permissions. (On Android, location permission may also be required in settings.)

**Q2: Why does the yellow LED keep fast blinking after configuration?**  
A2: The configuration was not successful. Please try again or check if the Wi-Fi password is correct.

**Q3: After configuration, the blue LED is on, but it's not connected to my intended Wi-Fi?**  
A3: The LinuxBox failed to connect to the new network and reverted to the previous connection. Please ensure the Wi-Fi name and password are correct.

**Q4: What is the LED status means?**  
A4: LED Status:  
- Yellow (slow blink): Waiting mode.  
- Yellow (fast blink): Configuring/Offline.  *(Note: This status indication may be subject to change in future firmware updates.)*
- Blue (solid on): Wi-Fi connected successfully.  


## 4. Alternative: LinuxBox Finder App (Open Source)

### 4.1 Download
- https://github.com/thirdreality/LinuxBox_Finder (APK or source code)  


### 4.2 Setup Steps

1. Power on the LinuxBox. If unconfigured, it will enter pairing mode automatically (yellow LED slow blinking). Alternatively, press the device button twice to manually start pairing.

<img width="240" alt="image" src="https://github.com/user-attachments/assets/67c50820-b855-4f84-a83b-233fc7a2552c" />

(Yellow LED = Pairing Mode)  


2. Open LinuxBox Finder App, search for the device, and select the target.

3. Follow the prompts to enter the Wi-Fi name and password, then send the configuration.

4. When configuration succeeds, the LinuxBox yellow LED will change to blue or other color.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/7dc4ed20-7a29-41f7-bb70-6992f15f598d" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/4cc0263c-eb47-4d40-bd04-f5c8c81b206c" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/14ad3e0f-9321-4623-8bfb-bc6b573ebfff" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/00a737d2-d382-4c4b-93cf-9bb79a2a68c6" />



> Note: For best results, connect the LinuxBox Finder App to the same local network. If configuration fails, please try again after the LinuxBox exits fast blinking mode, or restart the device.

> Note: If you want to switch to another WiFi network, go to the device details page and click "Unbind device".

