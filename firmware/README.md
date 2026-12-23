# Firmware

## Firmware I used

I uploaded the firmware to the Arduino Uno using the **Update Firmware** dialog inside Benbox Laser Engraver v3.7.99.

The controller profile visible in my setup was:

```text
UNO(328p)/Benbox Laser 123567/Makeblock Orion
```

The original setup folder I used contained a file named `firmware laser.hex`. I have not yet verified its exact version, source, or compatibility with the final pen-plotter configuration, so I have not included it as a confirmed firmware release in this repository.

## Upload procedure I followed

1. Connect the Arduino Uno to the computer using USB.
2. Open Benbox and launch the **Update Firmware** dialog.
3. Select the COM port assigned to the Arduino.
4. Select the `UNO(328p)/Benbox Laser 123567/Makeblock Orion` controller profile.
5. Choose the verified firmware HEX file.
6. Start the update and wait for it to finish before disconnecting the board.

The COM port shown in my screenshot is COM7. The port number will depend on the computer and USB connection.

## Why there is no Arduino sketch here

A `.hex` file contains compiled firmware; it is not the original editable Arduino source. I have not recovered the original `.ino` sketch, so I have not created a replacement and presented it as the firmware used in my project.

If I recover the original source, I will add it under `source/` and document its origin and required libraries.

## Before adding the HEX file

I will add the original binary only after confirming:

- It is the exact file used by my working final plotter.
- It matches the controller profile and servo-based pen-lift setup.
- Its source and redistribution terms are understood.

The intended directory structure would then be:

```text
firmware/
├── README.md
├── benbox_firmware_uno328p.hex
└── source/                 # only if the original source is recovered
```

Do not flash an unverified HEX file. Firmware compatibility matters, especially for the servo-controlled pen mechanism.
