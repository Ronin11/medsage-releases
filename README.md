# Medsage Device Firmware Releases

Pre-built firmware binaries for the [Medsage](https://github.com/Ronin11/medsage-device) medical device (CrowPanel ESP32-P4).

## For end users (Net Installer)

If your device already has the net installer flashed, just power it on. It will:
1. Show a WiFi setup screen — pick your network and enter the password
2. Automatically download the latest firmware from this repo
3. Flash it and reboot into Medsage

That's it. No cables or software needed after the initial flash.

## First-time setup (flashing the net installer)

You only need to do this once per device. After this, the device updates itself.

### Prerequisites

1. **VS Code** with the [ESP-IDF extension](https://marketplace.visualstudio.com/items?itemName=espressif.esp-idf-extension)
   - Install VS Code: https://code.visualstudio.com
   - Open VS Code, go to Extensions (Ctrl+Shift+X), search "ESP-IDF", install it
   - Run the ESP-IDF setup wizard: press Ctrl+Shift+P, type "ESP-IDF: Configure ESP-IDF Extension", select **ESP-IDF v5.4** and let it install

2. **USB-C cable** connected to the CrowPanel's USB-C port

### Flash the net installer

1. Clone the main device repo:
   ```bash
   git clone --recursive https://github.com/Ronin11/medsage-device.git
   cd medsage-device/device
   ```

2. Open the `device/` folder in VS Code

3. In the VS Code terminal:
   ```bash
   make netinstall-flash
   ```
   This builds the minimal net installer image and flashes it to the device.

4. The device will reboot and show "Medsage Installer" — follow the on-screen WiFi setup.

### Alternative: flash via ESP-IDF extension UI

1. Open the `device/netinstall/` folder in VS Code
2. Click the ESP-IDF icon in the sidebar
3. Select your serial port
4. Click "Build" then "Flash"

## For developers

### Publishing a new firmware release

From the `device/` directory of the main repo:

```bash
make release
```

This builds the firmware, generates a `manifest.json` with version + SHA256, and publishes both as a GitHub release here. Requires `gh` CLI authenticated.

### Manual release

1. Build: `make build`
2. Note the version from `CMakeLists.txt` and compute the SHA:
   ```bash
   shasum -a 256 build/medsage_device.bin
   ```
3. Create `manifest.json`:
   ```json
   {
     "version": "0.1.19",
     "sha256": "abc123...",
     "size_bytes": 2456789
   }
   ```
4. Create a release on this repo, upload `medsage_device.bin` and `manifest.json` as assets.

### Release asset format

Each release must contain exactly two assets:
- `manifest.json` — metadata (version, sha256, size_bytes)
- `medsage_device.bin` — the firmware binary

The net installer fetches `manifest.json` first, then downloads the binary and verifies its SHA-256 before flashing.
