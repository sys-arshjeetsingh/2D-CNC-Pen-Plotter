# Software Setup and Operation

This project used **Benbox Laser Engraver v3.7.99** to prepare drawings and control the Arduino-based plotter. Although the application is named a laser engraver, this build uses its **Servo** mode to operate a pen-lift mechanism.

## Software and files

The original setup folder shown during development contained:

| File | Type | Role / status |
|---|---|---|
| `Benbox.exe` | Windows application | Benbox application launcher |
| `Driver.exe` | Windows application | Appears to be a driver installer from its filename; exact driver and version must be verified |
| `firmware laser.hex` | Intel HEX firmware | Firmware file shown with the original setup files; confirm it is the exact firmware used by the working pen plotter before flashing |

The original Benbox interface screenshot displays version **V3.7.99**. The firmware selection dialog shows the controller profile `UNO(328p)/Benbox Laser 123567/Makeblock Orion`.

> **Safety and provenance:** These are third-party Windows executables and firmware. This repository documents the files used; it does not redistribute them. Obtain them from the original trusted source or the original project archive, check that the files are safe, and follow their applicable licence terms. Do not download similarly named files from untrusted mirrors. Do not run `Driver.exe` unless you have verified its source and purpose.

## Installation on Windows

The following is a cautious setup outline based on the files and workflow available from the original build. Exact installer prompts may differ.

1. Obtain the original Benbox package and verify its source.
2. If the package contains a driver installer, first identify which USB-serial driver it installs. Install it only if required for the Arduino to appear as a COM port and only after verifying the installer.
3. Connect the Arduino Uno to the computer using a suitable USB cable.
4. Open Windows **Device Manager** and check **Ports (COM & LPT)** to identify the COM port assigned to the Arduino. The port number varies by computer; do not assume it will be COM3 or COM7.
5. Launch `Benbox.exe`. If Windows blocks the application or reports a missing dependency, resolve that using a trusted source rather than downloading random DLL files.
6. In Benbox, select the detected serial port.
7. Open the firmware update dialog only when you have confirmed the correct firmware file and controller profile for this machine.

## Uploading the Benbox firmware

The builder reports uploading the firmware through Benbox's built-in updater rather than compiling a custom Arduino sketch.

1. Connect the Arduino Uno over USB and identify its current COM port.
2. Open Benbox's **Update Firmware** dialog.
3. Select the Arduino's COM port.
4. Select the controller profile shown in the original setup: `UNO(328p)/Benbox Laser 123567/Makeblock Orion`.
5. Choose the verified `.hex` firmware file.
6. Start the update and wait for the application to report completion. Do not disconnect the board during flashing.

**Important:** The file previously shown was named `firmware laser.hex`, but its exact version, provenance, and compatibility with the final servo-based plotter have not yet been independently verified. Do not flash it until you have confirmed it is the original firmware that successfully operated this machine. A HEX file is compiled firmware, not editable Arduino source code.

## Preparing and running a drawing

The builder confirms using Benbox to:
- Import an image.
- Draw directly in the application.
- Add text.
- Select the connected serial port.
- Configure job parameters.
- Select **Servo** mode for the pen-lift mechanism.

Typical operating sequence:

1. Open Benbox and connect to the Arduino through its COM port.
2. Import an image, or create a drawing/text inside Benbox.
3. Set the job's engraving/carving options as required by the installed firmware.
4. Select **Servo** mode (rather than Laser mode) for the pen-up/pen-down mechanism.
5. Check the preview and confirm the drawing fits within the machine's physical travel.
6. Test pen-up and pen-down movement and axis direction with the pen clear of the paper.
7. Run a small test design before attempting a larger drawing.

The Benbox screenshots show controls labelled **Low light**, **Intensity**, **Speed**, **Time**, **Step**, and **Carve Mode**, as well as **Discrete/Continuous** and **Laser/Servo** choices. Their correct values depend on the firmware and machine calibration. The values visible in a screenshot should not be treated as verified settings for this plotter. In particular, laser intensity settings are not a measure of pen pressure.

## Arduino IDE

Arduino IDE was available in the development workflow, but the builder reports that the final firmware was uploaded through Benbox. This repository therefore does not claim to contain a custom Arduino sketch. If the original editable `.ino` source is later recovered, add it under `firmware/source/` and document its origin and required libraries.

## Troubleshooting checklist

- **Arduino COM port not shown:** Check the USB cable, try another USB port, and inspect Device Manager. Install a verified USB-serial driver only if Windows needs one.
- **Benbox cannot connect:** Close other serial-terminal/programming applications that may be using the same COM port, then reconnect and reselect the port.
- **Firmware update fails:** Recheck the COM port, board selection, firmware provenance, and compatibility. Do not repeatedly flash random firmware files.
- **Pen does not lift/lower:** Confirm Servo mode is selected and verify the servo wiring and firmware compatibility. Do not assume a pin number or servo angle; obtain it from the actual build.
- **Drawing is mirrored or axes move in the wrong direction:** Stop the job and verify the machine's axis orientation and configuration before continuing.
- **Drawing is out of bounds:** Reduce the design size and confirm the usable travel area before running it again.

## Details still to add

- Original trusted download/source for Benbox v3.7.99.
- Verified purpose and version of `Driver.exe`.
- Confirmation that `firmware laser.hex` is the exact firmware used for the final plotter.
- Actual successful COM-port connection and firmware-update procedure.
- Tested Benbox parameter values for this machine.
- Supported image formats and any conversion limitations.
- Screenshots of the actual setup and a link to the working demonstration video.
