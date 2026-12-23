# Benbox Installation Guide

This folder is intended to hold the Benbox setup package used with my 2D CNC pen plotter.

I used **Benbox Laser Engraver v3.7.99** on Windows. The software is named for laser engravers, but I use its **Servo** mode to control the SG90 pen-lift mechanism.

## 1. Extract the setup package

If the setup is provided as a split 7-Zip archive:

1. Download **all** archive parts.
2. Keep every part in the same folder.
3. Make sure the filenames have the same base name and retain the numbered endings, for example:
   - `Benbox-Setup.7z.001`
   - `Benbox-Setup.7z.002`
4. Right-click the `.001` file and extract it with 7-Zip. Do not extract each part separately.

If the setup is provided as a single archive, extract that archive normally.

## 2. Install Benbox

1. Open the extracted setup folder.
2. Locate the Benbox installer/application supplied with the package.
3. Run the installer and follow its prompts.
4. Launch Benbox and confirm that the application opens.

The version shown in my project setup is **3.7.99**. Installer filenames can differ between packages.

> **Safety and trust:** Benbox is legacy third-party software. Only run the installer and any bundled driver after checking where the files came from and scanning them with your security software. Do not run a file such as `Driver.exe` just because it is included in the folder; first verify which USB-serial chip your Arduino/USB adapter uses and whether Windows already has the required driver.

## 3. Connect the Arduino Uno

1. Connect the Arduino Uno to the PC using a USB data cable.
2. Open **Windows Device Manager**.
3. Expand **Ports (COM & LPT)** and note the COM port assigned to the board.
4. Open Benbox and select that COM port.

The COM number is assigned by Windows and may be different on another computer. My screenshot showed **COM7**; do not assume COM7 will be used on your PC.

If no port appears, check the USB cable and Device Manager first. Install a suitable, verified USB-serial driver only if Windows needs one.

## 4. Upload firmware through Benbox

I uploaded the firmware to the Arduino Uno using Benbox's built-in **Update Firmware** tool.

The controller profile displayed in my setup was:

```text
UNO(328p)/Benbox Laser 123567/Makeblock Orion
```

General process:

1. Keep the Arduino connected over USB.
2. Open Benbox's **Update Firmware** dialog (the firmware/lightning icon).
3. Select the COM port shown in Device Manager.
4. Select the controller profile used by the machine.
5. Browse to the compatible firmware `.hex` file.
6. Start the update and wait for it to complete before disconnecting the board.

**Important:** Do not select a random HEX file. The file named `firmware laser.hex` was present in my original setup folder, but I have not yet confirmed its source or compatibility with this exact pen-plotter configuration. Verify the correct firmware before flashing.

## 5. First connection and test

1. Reopen Benbox after firmware installation, if required.
2. Select the Arduino's current COM port.
3. Select **Servo** mode for the pen-lift mechanism (not Laser mode).
4. Test axis movement and pen lift/lower behaviour with the pen clear of the paper.
5. Run a small test drawing before attempting a larger design.
6. Keep the machine within its physical travel limits.

The configuration values documented from my own Benbox screenshots are in [the software setup and operation guide](../README.md). Those values are observations from my setup, not universal settings.

## Troubleshooting

| Problem | What to check |
|---|---|
| No COM port appears | USB data cable, Device Manager, and the correct USB-serial driver |
| Benbox cannot connect | Correct COM port; close other applications that may be using it |
| Firmware update fails | COM port, controller profile, HEX file compatibility, and USB connection |
| Pen does not lift/lower | Servo mode, servo wiring, and firmware compatibility |
| Axis moves in the wrong direction | Stop the job and verify axis configuration before plotting |

## Notes

- Benbox v3.7.99 is the version I used for this project.
- Firmware upload for the final machine was performed through Benbox.
- Arduino IDE was also part of my development setup, but I have not recovered an editable custom `.ino` source file.
- The installation package and bundled drivers are third-party software; check their licensing and provenance before redistributing or installing them.
