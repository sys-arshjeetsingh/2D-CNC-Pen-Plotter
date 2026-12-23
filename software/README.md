# Benbox Software Setup and Operation

I used **Benbox Laser Engraver v3.7.99** to prepare drawings and control my Arduino-based pen plotter. Although the application is named a laser engraver, my project uses its **Servo** mode to operate a pen-lift mechanism.

## 1. Files from my original setup

The setup folder I used contained these files:

| File | Type | What I used it for |
|---|---|---|
| `Benbox.exe` | Windows application | Launching Benbox |
| `Driver.exe` | Windows application | Driver installer; exact driver/version still needs verification |
| `firmware laser.hex` | Intel HEX firmware | Firmware file shown with the setup; exact compatibility still needs confirmation |

The application screenshot shows version **V3.7.99**. I have not included the third-party Windows executables in this repository. Before running any installer, verify its source and purpose. In particular, do not run `Driver.exe` simply because of its filename.

## 2. Connecting the Arduino

1. Connect the Arduino Uno to the computer using a USB cable.
2. Open Windows **Device Manager**.
3. Expand **Ports (COM & LPT)** and identify the COM port assigned to the Arduino.
4. Launch `Benbox.exe`.
5. Select the detected serial port in Benbox.

The COM port number can differ between computers. My firmware-update screenshot shows **COM7**, but that is the port assigned on my computer, not a fixed setting for every installation.

## 3. Firmware upload through Benbox

I used Benbox's built-in **Update Firmware** dialog to upload firmware to the Arduino Uno.

The controller profile visible in my setup was:

```text
UNO(328p)/Benbox Laser 123567/Makeblock Orion
```

My recorded workflow was:

1. Connect the Arduino Uno and identify its COM port.
2. Open Benbox's **Update Firmware** dialog.
3. Select the detected COM port.
4. Select the controller profile shown above.
5. Choose the firmware HEX file.
6. Start the update and wait for the process to finish before disconnecting the board.

> **Firmware note:** The original setup folder contained a file named `firmware laser.hex`. I still need to verify that this is the exact firmware used by the final servo-based pen plotter and confirm its source/version before including it as a downloadable project file. A HEX file is compiled firmware, not the editable Arduino sketch.

## 4. Preparing a drawing

Benbox lets me prepare a job in more than one way:

- Import an image into the workspace.
- Draw shapes directly in the application.
- Add text.
- Configure the job before sending it to the machine.

After preparing the design, I select the connected serial port and check the workspace/preview before starting a plot.

## 5. Axis and servo configuration shown in my setup

One of my Benbox screenshots shows the configuration panel with these displayed values:

| Setting | X | Y |
|---|---:|---:|
| STEP | 2 | 3 |
| DIR | 5 | 6 |
| MIN | -1 | -1 |
| MAX | -1 | -1 |
| PPM | 1020 | 1020 |

The same panel displays:

| Setting | Displayed value |
|---|---:|
| LASER | 12 / 12 |
| SERVO | 11 / 12 |
| FEED RATE | 1500 |

These are the values visible in my screenshot, not a guarantee that they will work on another machine or firmware build. I have not independently verified every field's meaning or whether the values are firmware defaults, editable pin assignments, or calibration settings. Check the actual machine and firmware before changing them.

## 6. Selecting Servo mode and plotting

My pen-lift mechanism uses the SG90 servo, so I select **Servo** mode rather than Laser mode.

My general plotting workflow is:

1. Open Benbox and connect to the Arduino through its COM port.
2. Import an image, or create a drawing/text in the workspace.
3. Check the design position and size against the machine's available travel.
4. Select Servo mode for the pen mechanism.
5. Check pen lift/lower behaviour and axis movement with the pen clear of the paper.
6. Run a small test design first.
7. Start the full drawing only after the test behaves as expected.

The interface also displays controls such as **Low light**, **Intensity**, **Speed**, **Time**, **Step**, **Carve Mode**, and **Discrete/Continuous**. I have not documented validated values for all of these controls. In particular, laser intensity should not be interpreted as pen pressure.

## 7. Arduino IDE

Arduino IDE was part of the tools available during development, but I uploaded the firmware for the final machine through Benbox. I have not added a custom `.ino` sketch because I have not recovered the original editable source code.

## 8. Troubleshooting notes

- **Arduino COM port does not appear:** Check the USB cable and Device Manager. Install a verified USB-serial driver only if Windows requires one.
- **Benbox cannot connect:** Check that the selected COM port is correct and that another application is not using it.
- **Firmware update fails:** Recheck the port, controller profile, firmware file, and compatibility. Do not try random HEX files.
- **Pen does not lift or lower:** Confirm Servo mode and inspect the actual servo wiring and firmware compatibility.
- **Axes move in the wrong direction:** Stop the job and verify the axis configuration before continuing.
- **Drawing goes beyond the working area:** Reduce the design size and confirm the machine's usable travel.

## 9. Items I still need to verify

- Original trusted source for Benbox v3.7.99.
- Exact purpose/version of `Driver.exe`.
- Source and compatibility of `firmware laser.hex`.
- Supported image formats.
- Tested job settings for my machine.
- Exact servo pen-up and pen-down angles.
- A video link showing the complete plotting process.
