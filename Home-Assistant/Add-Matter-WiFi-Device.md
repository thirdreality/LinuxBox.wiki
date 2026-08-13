# How to Add a Matter over WiFi Device to LinuxBox

Currently, Matter over WiFi devices can be added via the Home Assistant App or via the Python Matter Server WebView.

## Add via Home Assistant App

1. The app can automatically discover Home Assistant on the local network.
2. If you have previously connected to another HA instance, delete the old configuration first.
3. In the app, go to `Menu → Settings → Devices & Services → Add Integration → Add Matter device → "No, it's new"`.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/e8748f94-4f97-448f-b9c0-ff216b80ae85" />

4. Put the Matter device into pairing mode (follow the device's own instructions).
5. Choose "Open Camera here" or "Setup without QR code" to add the device.

<img width="250" height="500" alt="image" src="https://github.com/user-attachments/assets/6bb227d1-7f2e-4c30-9ead-dc43b819fb84" />

6. Follow the app prompts to complete device addition.

## Add via WebView (Advanced)

> ⚠️ This is not a standard method and may not work for all Matter devices. If it fails after one retry, use the Home Assistant App instead.

1. In your browser, enter `http://<ip_address>:5580` to access the Python Matter Server.
2. Click "Commission node" → "Commission new WiFi device".
3. For the first operation, enter the SSID and password of the WiFi network.

<img width="360" alt="image" src="https://github.com/user-attachments/assets/0ac44805-f0d9-4dfb-9089-9318adc96862" />

4. Put the Matter device into pairing mode.
5. Enter the device's manual code and click "Commission".

<img width="230" alt="image" src="https://github.com/user-attachments/assets/ef3d3f03-2716-4423-988e-6a3bcda4e64b" />

6. Wait for commissioning to complete.
