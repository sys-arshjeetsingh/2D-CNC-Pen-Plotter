# Software

## Benbox Laser Engraver

The builder used **Benbox Laser Engraver v3.7.99** as the drawing and machine-control application.

Confirmed uses:

- Importing image files for plotting.
- Drawing directly in the application.
- Adding text.
- Selecting the Arduino serial/COM port.
- Configuring job parameters shown in the interface, including speed, step, time, intensity, and carving mode.
- Selecting Servo mode for the pen-lift mechanism.
- Initiating firmware update through the application's firmware updater.

The exact image formats, parameter values used for successful drawings, and exact Benbox download source are not yet recorded.

## Firmware update workflow used

The supplied screenshot shows the Benbox **Update Firmware** dialog with:
- A serial port selector (the screenshot shows COM3).
- Controller profile: `UNO(328p)/Benbox Laser 123567/Makeblock Orion`.
- A firmware file picker.

The builder reports uploading the firmware through Benbox after selecting the port to which the Arduino was connected. The exact HEX file and its version must be added/verified before this repository can provide a reproducible firmware installation.

## Arduino IDE

Arduino IDE was part of the tools available during development, but the builder reports that the final firmware was uploaded through Benbox. This repository therefore does not claim to contain a custom Arduino sketch.

## Third-party software

This repository documents the software workflow; it does not redistribute Benbox, its driver installer, or other third-party executables. Check the software publisher's official distribution and licensing terms before downloading or redistributing installers.

## Reproduction checklist

1. Install a compatible Benbox release from a trusted source.
2. Connect the Arduino Uno by USB and identify its COM port.
3. Confirm the controller profile matches the firmware intended for this machine.
4. Use the verified firmware file; do not select an arbitrary HEX file.
5. Configure Servo mode for the pen-lift mechanism.
6. Start with a small test drawing and conservative settings.
7. Record the exact Benbox settings that work with the physical machine.

## Still to document

- Exact Benbox installer/source and version used on the original computer.
- Exact firmware HEX filename, version, and source.
- Supported image import formats.
- Confirmed settings for speed, step, time, intensity, and carving mode.
- Whether the original workflow requires a separate USB driver and which driver package/version.
