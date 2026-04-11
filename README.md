# Medsage Device Firmware Releases

Pre-built firmware binaries for the [Medsage](https://github.com/Ronin11/medsage-device) medical device (CrowPanel ESP32-P4).

## What's here

Each release contains:
- **`medsage_netinstall_merged.bin`** — the net installer (flash this once, then never again)
- **`medsage_device.bin`** — the full firmware (downloaded automatically by the installer)
- **`manifest.json`** — version + SHA-256 metadata

You only need to flash the **net installer** once. After that, the device updates itself over WiFi.

The `_merged.bin` file is a self-contained image with the bootloader, partition table, and app all bundled together — flashable in one command at offset `0x0`.

## Flashing the net installer

You need a USB-C cable and ~5 minutes. No source code, no compilers, no IDE.

### 1. Install esptool

`esptool` is the official Espressif flashing tool. It's a single Python package.

**Windows / macOS / Linux:**
```bash
pip install esptool
```

If you don't have Python, install it from [python.org](https://www.python.org/downloads/) first.

### 2. Download the net installer

Grab `medsage_netinstall_merged.bin` from the [latest release](https://github.com/Ronin11/medsage-releases/releases/latest).

### 3. Plug in the device

Connect the CrowPanel to your computer via USB-C. Note the serial port:
- **Windows:** `COM3` (check Device Manager)
- **macOS:** `/dev/tty.usbserial-*` (run `ls /dev/tty.usb*`)
- **Linux:** `/dev/ttyUSB0` or `/dev/ttyACM0` (run `ls /dev/ttyUSB* /dev/ttyACM*`)

### 4. Flash it

```bash
esptool.py --chip esp32p4 --port <YOUR_PORT> --baud 460800 write_flash 0x0 medsage_netinstall_merged.bin
```

Replace `<YOUR_PORT>` with your serial port from step 3.

This single command writes the bootloader, partition table, and net installer app all at once.

### 5. Done

The device will reboot and show the WiFi setup screen. Pick your network, enter the password, and it will automatically download and install the latest Medsage firmware.

That's it. Future updates happen over WiFi — no cable needed.

## Troubleshooting

**"Permission denied" on Linux:**
```bash
sudo usermod -a -G dialout $USER
# log out and back in
```

**Device not detected:**
- Try a different USB-C cable (some are charge-only)
- Hold the BOOT button while plugging in to force download mode

**Flash succeeds but device shows nothing:**
- Press the RESET button on the back of the CrowPanel

## For developers

Publishing new releases is automated from the [main repo](https://github.com/Ronin11/medsage-device):

```bash
cd device && make release
```

This builds the firmware, generates `manifest.json`, and publishes both binaries here as a GitHub release.
