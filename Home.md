# Welcome to the Third Reality Linux Box Dev Wiki!

## About Third Reality Linux Box Dev Edition

- **Hardware Specifications:** Quad-core CPU, 2GB of RAM, 8GB of Flash storage, 2.4GHz and 5GHz Wi-Fi, Bluetooth/BLE, Zigbee, and Thread radio support. USB expansion is supported for additional radio or storage devices.
- **Open Source Development:** Fully supported with all source code available on GitHub. Customers can re-flash the device using the tools provided in the GitHub repository.
- **Out-of-the-Box Experience:** Comes preloaded with an Armbian Linux environment, supporting dual-band Wi-Fi (2.4GHz + 5GHz). A factory reset will restore the device to a clean Linux environment.
- **Pre-Installed Software:** Comes pre-installed with Home Assistant (Core + Matter). For Zigbee, Home Assistant can run in either ZHA or Zigbee2MQTT (Z2M) mode, and you can switch between them at any time. With USB storage support, customers can easily install or update the software in minutes.
- **OTA Updates:** System-level OTA updates are supported by the device, while app-level OTA updates are managed separately by each application.
- **Third Reality App:** Assists customers in configuring the network and installing one of the pre-configured packages.

## Documentation Index

### Setup & Installation
- [Compile the Firmware](How-to-Compile-firmware) — Build the LinuxBox image from source.
- [Burn the Image](How-to-burn-the-image-to-LinuxBox) — Flash a firmware image using the USB Burning Tool.
- [Connect to Wi-Fi](How-to-connect-the-Linuxbox-to-WIFI) — Set up networking with the 3R-Installer app (no Ethernet port).
- [Flash the Zigbee/Thread Board](How-to-flash-the-zigbee-thread-board) — Re-flash the BL706 sub-board firmware.

### Maintenance
- [Backup & Restore Guide](LinuxBox-Backup-Restore-User-Guide) — Back up and restore apps, data, and system state via USB.
- [Upgrade Software Quickly](How-to-upgrade-software-quickly) — Fast software upgrade workflow.

### Application Guides
- [Home Assistant](Tricks-for-Homeassistant) — Install HA, add Zigbee/Matter/Thread devices.
  - [Install Home Assistant](Home-Assistant/Install-Home-Assistant)
  - [Add a Zigbee Device](Home-Assistant/Add-Zigbee-Device)
  - [Add a Matter over WiFi Device](Home-Assistant/Add-Matter-WiFi-Device)
  - [Add a Matter over Thread Device](Home-Assistant/Add-Matter-Thread-Device)
- [ZHA & Z2M Mode Switching](Tricks-for-ZHA&Z2M) — Switch between ZHA and Zigbee2MQTT modes.

### Reference
- [FAQ](FAQ) — Default credentials, BLZ, boot troubleshooting, and more.
