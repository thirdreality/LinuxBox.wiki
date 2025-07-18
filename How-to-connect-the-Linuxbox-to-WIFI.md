
LinuxBox has no Ethernet port. So how do you connect it to a network?

## LinuxBox WIFI Setup Overview

There are two methods:

### 1. 3R-Install.app
- Download links:
  - [Google Play](https://play.google.com/store/search?q=3r-installer&c=apps)
  - [App Store](https://apps.apple.com/us/app/3r-installer/id6464381752)

### 2. LinuxBox Finder App
- This is a open source project. Download link: [GitHub - LinuxBox_Finder](https://github.com/thirdreality/LinuxBox_Finder)

## Detailed Setup Instructions

### Method 1: Using 3R-Install.app (Bluetooth Setup)
1. Download and install 3R-Install.app from your mobile app store.
2. Power on the LinuxBox. If it has not been configured for a network, it will automatically enter pairing standby mode (yellow LED slow blinking); you can also press the device button twice to enter pairing mode.
3. Turn on Bluetooth on your phone and launch 3R-Install.app.
4. In the app, look for a device named `3RHUB-XXX`. Follow the prompts to select Wi-Fi and enter the password, then send the configuration.
5. After LinuxBox receives the Wi-Fi name and password, it will begin connecting to the network. At this point, the LinuxBox enters pairing mode (yellow LED fast blinking).
6. When configuration is successful, the LinuxBox **blue LED** will remain on or show another status.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/4d0a65f1-a6ec-4724-b497-e4891ddf6da8" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/1be04881-844e-44fc-ad4a-5267bb9b73e9" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/ff400362-aa89-48fb-ab44-4b838ae63a31" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/cb339416-5604-4c49-bba3-f1ff80bf547d" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/2a43b71b-55cd-4547-9c25-3979d0964817" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/89ee81ab-2a33-4bbf-aa02-bd07726ce365" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/e64f41a3-aced-4725-92d1-cc4a3fc75ada" />

> Note: Keep your phone close to the LinuxBox to avoid signal interference. If configuration fails, please try again after the LinuxBox exits fast blinking mode, or restart the device.

### Method 2: Using LinuxBox Finder App
1. Download the LinuxBox Finder APK from [GitHub - LinuxBox_Finder](https://github.com/thirdreality/LinuxBox_Finder) and install it, or build from source.
2. Power on the LinuxBox and ensure it is in pairing mode (yellow LED slow blinking).
3. Open LinuxBox Finder, search for the device, and select the target.
4. Follow the prompts to enter the Wi-Fi name and password, then send the configuration.
5. When configuration succeeds, the LinuxBox yellow LED will remain on or turn off.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/7dc4ed20-7a29-41f7-bb70-6992f15f598d" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/4cc0263c-eb47-4d40-bd04-f5c8c81b206c" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/14ad3e0f-9321-4623-8bfb-bc6b573ebfff" />


> Note: For best results, connect the LinuxBox Finder App to the same local network. If configuration fails, please try again after the LinuxBox exits fast blinking mode, or restart the device.

## Frequently Asked Questions (FAQ)

**Q1: Why can't Bluetooth find the LinuxBox device?**  
A1: Make sure the device is in pairing mode (yellow LED slow blinking). If not, restart or press the button twice. Ensure Bluetooth is enabled and the app has Bluetooth permissions. (On Android, location permission may also be required in settings.)

**Q2: Why does the yellow LED keep fast blinking after configuration?**  
A2: The configuration was not successful. Please try again or check if the Wi-Fi password is correct.

**Q3: After configuration, the blue LED is on, but it's not connected to my intended Wi-Fi?**  
A3: The LinuxBox failed to connect to the new network and reverted to the previous connection. Please ensure the Wi-Fi name and password are correct.

