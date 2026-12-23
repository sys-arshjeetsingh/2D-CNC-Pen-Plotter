# Firmware

## Firmware used by the project

The builder reports that firmware was uploaded to the Arduino Uno through Benbox's built-in **Update Firmware** dialog. The screenshot shows the controller profile:

```text
UNO(328p)/Benbox Laser 123567/Makeblock Orion
```

The project files previously shown include a file named `firmware laser.hex`. It has not yet been added to this repository, and its exact identity/version/source has not been independently verified.

## Why there is no .ino sketch here

A `.hex` file is compiled firmware. It is not the original editable Arduino source code. Since the builder has not supplied the original sketch/source, this repository does not invent or substitute a new `.ino` program.

## Adding the original HEX file

Before committing the binary, verify that it is the exact file used by the working plotter and that its redistribution is permitted. If verified, add it to this directory with a descriptive filename, for example:

```text
firmware/
├── README.md
└── benbox_firmware_uno328p.hex
```

Document its source, version/date, controller profile, and checksum if available.

## Upload procedure (as reported)

1. Connect the Arduino Uno to the computer by USB.
2. Open Benbox's firmware update dialog.
3. Select the COM port assigned to the Arduino.
4. Select the matching `UNO(328p)/Benbox Laser 123567/Makeblock Orion` profile.
5. Choose the verified firmware HEX file.
6. Start the update and wait for completion.

The exact dialog labels and firmware compatibility may vary by Benbox version. Do not flash an unverified HEX file.

## Firmware/source still needed

- Original `firmware laser.hex` file.
- Confirmation that this is the exact firmware used by the final pen plotter.
- Firmware version/source or download reference.
- Original Arduino sketch, if one exists separately.
