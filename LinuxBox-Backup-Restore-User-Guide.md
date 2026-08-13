## Application Scenarios

During the use of LinuxBox devices, you may encounter the following situations: the device has installed a large number of applications, or connected a large number of devices, but due to system upgrades or other reasons, you need to flash the firmware, or replace with a new device.
In traditional ways, you need to reinstall and configure all applications one by one, add devices one by one, which is tedious and time-consuming.

To solve this pain point, LinuxBox provides a backup/restore mechanism to help users quickly restore the system state before flashing.

## Technical Principles

LinuxBox's backup/restore mechanism is based on the following core technologies:

### 1. Data Backup Mechanism
- **Application Data Backup**: Saves user application configuration files, databases, user accounts, etc.
- **Runtime State Backup**: Saves user application runtime states, enable states, etc.
- **System Data Backup**: Backs up system configurations, WIFI settings, and other critical system information

### 2. USB Automated Deployment
- **USB Installation Mechanism**: Supports automatic application installation from USB devices
- **System Recovery Mechanism**: Automatically identifies and restores backed up system configurations

## Operation Steps

> ⚠️ Note: Please confirm that there are no channel switching operations or zigbee working mode modification operations before starting the backup. If there are, it is recommended to wait 2-3 hours after the program runs before backing up data

### Preparation Phase
1. **Prepare Storage Device**
- Prepare a USB storage device with sufficient capacity (recommended to use a blank disk)
- Ensure the USB device is properly formatted and can be read/written normally

2. **Preparation Phase**
- If you want silent backup data, you can create a directory `R3Backup` in the USB drive in advance
- And create an empty file named `.enable-backup` under the `R3Backup` directory. This file will be automatically deleted after the backup is completed

```
/mnt
└── R3Backup
    └── .enable-backup
```


### Backup Phase

3. **Connect Device**
- Insert the USB device into the USB interface of LinuxBox
- Wait for the system to recognize the storage device. If recognition is successful, the LED on Linuxbox will show in the form of slow green light flashing

4. **Silent Backup Method**
- **Silent Method**: After following step 2, the system will automatically backup application data, system configurations, and application states

5. **Manual Backup Method**

- **Graphical Interface Method**: Launch the backup function through the ​​3R-Installer.app application

<img width="240" alt="680289a89f42786f070d56de3a68cc93" src="https://github.com/user-attachments/assets/bdc60f8d-ecd9-44a3-8625-0cd1f44727a6" />

<img width="240" alt="7ba3f844ccf23289a62c088d45c09597" src="https://github.com/user-attachments/assets/2b1f600d-7042-4b8f-a084-a58182d091d1" />

<img width="240" alt="a55a9e136c96ad405af163de6b1879d5" src="https://github.com/user-attachments/assets/2c577bd7-e5ba-450e-b4a0-bbe275b33bd5" />


- **Command Line Method**: Use USB Debug board to connect to LinuxBox, use command line tools to execute backup commands

```
supervisor setting backup
```

- The system will automatically backup application data, system configurations, and application states

> ⚠️ Note: Linuxbox defaults to keeping a maximum of 5 latest backup files

### System Reinstallation Phase
6. **Execute Flashing Operation**
- If you need to flash Linuxbox for upgrade, follow the standard process to flash LinuxBox
- Ensure the flashing process is complete and error-free

<img width="400" alt="4368c63836c626d6132a6575918a2d9" src="https://github.com/user-attachments/assets/d198bfad-da61-4aa3-8022-bd2131bf60b1" />

- If you need to factory reset LinuxBox, you can use ​3R-Installer.app operation, or call `/lib/armbian/factory-reset.sh` through commands to complete

### Prepare Recovery Resources
7. **Prepare Installation Packages**
- Put the .deb software packages that need to be installed into the `R3Install` directory of this USB device. The required deb files for installation can be obtained from `https://github.com/thirdreality/LinuxBox-Installer`

<img src="https://github.com/user-attachments/assets/d4d54b0b-8c25-4c62-96a0-e85d3c7cb6d3" width="20%">
<img src="https://github.com/user-attachments/assets/7f7f31bf-f672-46ea-b702-8d420eb35b8c" width="20%">
<img src="https://github.com/user-attachments/assets/60567cdf-5f89-4796-b1a9-f7cfffdd5047" width="20%">

- If you need to silently restore backed up content, you need to create an empty file named `.enable-restore` under `R3Backup`. This file will be automatically deleted after the restore is completed

```
/mnt
├── R3Backup
│   ├── .enable-restore
│   └── setting_20250819035544.tar.gz
└── R3Install
    ├── board_firmware_1.04.01.deb
    ├── hacore_2025.6.6.deb
    ├── hacore-config_2025.6.3.deb
    ├── otbr-agent_2025.08.15.deb
    ├── python3_3.13.3.deb
    └── zigbee-mqtt_2.5.1.deb
```

### Recovery Phase
8. **Silent Restore Method**
- After the LinuxBox system starts, insert the USB device containing backup data
- If the USB drive is successfully recognized, the LED on Linuxbox will show in the form of slow green light flashing
- The system will automatically detect backup files on the USB drive. If multiple backup files exist, it will select the latest one for restore operation
- Wait for the system to complete application installation and configuration recovery. If the user previously configured valid WIFI, when the system completes restore, the LED usually shows in the form of steady blue light

9. **Manual Restore Method**

- **Graphical Interface Method**: Restore backup function through the ​​3R-Installer.app application

<img width="240" alt="b56b20e54da95ee9096d7b7f36b829d7" src="https://github.com/user-attachments/assets/f826a763-d910-4581-b2dc-267fcf3f0cac" />

<img width="240" alt="a8b6c76a431c135a13a9edb623a6ee96" src="https://github.com/user-attachments/assets/27e1ef50-65f5-45f3-b4af-62c3c0cae177" />

<img width="240" alt="c9d35c84b9535f6efb932800a6524180" src="https://github.com/user-attachments/assets/fd6e8f4f-9dfb-47b6-8adf-811a7b1fa5df" />


If there are multiple backup files in the USB drive, users can select the file that needs to be restored according to the timestamp

- **Command Line Method**: Use USB Debug board to connect to LinuxBox, use command line tools to execute backup commands

```
supervisor setting restore
```

If multiple backup files exist, it will select the latest one for restore operation

- Wait for the system to complete application installation and configuration recovery. If the user previously configured valid WIFI, when the system completes restore, the LED usually shows in the form of steady blue light

## Precautions

- During the backup process, please ensure the USB device has sufficient storage space
- Before flashing, please confirm the backup has been successfully completed
- Do not disconnect the USB device during backup and restore processes
- It is recommended to perform regular backups to ensure data security


## Troubleshooting

During backup/restore, issues may occur due to the following special cases:
- Updating the zigbee/thread board firmware using `board_firmware.deb`;
- Restoring a backup from this device onto another different device;

Here are the fixes:

### ZHA Issue
When this happens, go to Settings and you will see a new Home Assistant repair issue: "Zigbee network settings have changed".

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c03e0bb8-1492-48a9-a32c-6569730f5d91" />

Click the issue and select "Restore backup (recommended)".
Then follow the on-screen prompts to proceed.


<img width="400" alt="image" src="https://github.com/user-attachments/assets/626aa2e7-5056-4285-a796-6a04b926af76" />


### Zigbee2MQTT Issue

On the Dashboard, you may see two "Zigbee2MQTT Bridge" entries. Click the greyed-out, unavailable one and delete it as prompted.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/6fbf04f4-26fc-4bfc-94ac-22bc137f25bd" />

### Thread Issue

Go to Settings > Thread > Configuration. If Preferred network is empty, select OpenThread from the list, then click:
- Add to preferred network
- Use route for Android+IOS credentials

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f76ee57d-df68-4c17-a5c2-4ff6155d660e" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/fa74d092-7f59-4932-8b46-553c09811c75" />


### Bluetooth Issue

Under "Needs attention", click Delete from the dot menu.

In the "Discovered" card, click Add and follow the prompts.

<img width="450" alt="image" src="https://github.com/user-attachments/assets/e56bf6b7-008f-48f5-b9e0-fd5db89b3ca0" />


## Technical Advantages

LinuxBox's backup/restore mechanism has the following advantages:
- **One-click Operation**: Simplifies traditional manual backup and restore processes
- **Intelligent Recognition**: Automatically identifies and processes different types of application data
- **Integrity Guarantee**: Ensures complete system state recovery
- **Flexibility**: Supports multiple backup and restore methods

By properly utilizing this mechanism, users can significantly improve system maintenance efficiency and reduce the workload of reconfiguration.

