# How to Add a Matter over Thread Device to LinuxBox

> Note: Adding Matter over Thread devices is more complex than WiFi. The Companion App operations on Android phones are especially important — do not skip them!

## Add via Home Assistant App

1. The app can automatically discover Home Assistant on the local network.
2. If you have previously connected to another HA instance, delete the old configuration first.
3. **(Android only)** In the app, go to `Menu → Companion App → Troubleshooting → Sync Thread credentials`, and complete the sync.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/4b577a80-1ffd-42d2-bc97-c33f6317bd39" />
<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/2b64a674-fcda-48b7-b6ec-ac512a784fe4" />

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/5f077feb-d69a-4b19-8ac4-72e69bd9e018" />
<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/2d733aca-14cd-4b7f-bad1-4523b972258c" />

4. In the app, go to `Menu → Settings → Devices & Services → Add Integration → Add Matter device → "No, it's new"`.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/e8748f94-4f97-448f-b9c0-ff216b80ae85" />

5. Put the Matter device into pairing mode first.
6. Choose "Open Camera here" or "Setup without QR code" to scan the QR code or enter the manual code.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/6bb227d1-7f2e-4c30-9ead-dc43b819fb84" />

7. Follow the app prompts to complete device addition.

## Add via WebView (Advanced)

> ⚠️ This is not a standard method and may not work for all Matter devices. If it fails after one retry, use the Home Assistant App. If possible, contact the device manufacturer for support.

### Get the Thread Dataset

In your browser, enter `http://<ip_address>:8123` → `Settings → Devices & Services → Thread → CONFIGURE → Click the "!" on "Preferred network"` → Copy the string next to "Active dataset TLVs:".

<img width="360" alt="image" src="https://github.com/user-attachments/assets/8e3e746b-ba4e-41cf-8479-1b8e3ce71b00" />

Or use command line on the device:

```bash
ot-ctl dataset active -x
```

### Commission the Device

1. In your browser, enter `http://<ip_address>:5580` to access the Python Matter Server.
2. Click "Commission node" → "Commission new Thread device".
3. Paste the Thread dataset and click "Set Thread Dataset".

<img width="240" alt="image" src="https://github.com/user-attachments/assets/d91f28d0-d5d9-4433-a04d-4615c63bb84e" />

4. Put the Matter device into pairing mode.
5. Enter the device's manual code and click "Commission".

<img width="240" alt="image" src="https://github.com/user-attachments/assets/2d437c32-850e-4a46-9eef-4d202fca76ab" />

6. Wait for commissioning to complete.
