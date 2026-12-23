# 2D CNC Pen Plotter

I built this 2D CNC pen plotter as a hands-on project to explore electronics, motion control, and automation. The project started with a small proof-of-concept in Class 7 using motors salvaged from an old hard-disk drive. I revisited and improved the design in Class 10, building a larger version with two NEMA 17 stepper motors and a servo-controlled pen holder.

The final machine takes a drawing prepared in **Benbox Laser Engraver v3.7.99** and reproduces it on paper by moving a pen along the X and Y axes.

> This repository is my project record: it covers the two development stages, the hardware I used, and the software workflow. I have kept details that I have not verified (such as exact motor ratings and calibration values) clearly marked instead of guessing them.

## Project at a glance

| | Details |
|---|---|
| Controller | Arduino Uno (ATmega328P) |
| Motion control | CNC Shield V3 with two A4988 drivers |
| X/Y motion | Two NEMA 17 stepper motors |
| Pen lift | SG90 servo motor |
| Frame | MDF board |
| Axis mechanism | Threaded rod and nut for drive; parallel smooth rod for guidance |
| Power used | 12 V, 2.5 A DC adapter |
| Drawing/control software | Benbox Laser Engraver v3.7.99 |

## Final build

This is the improved version I built in Class 10, with separate stepper motors driving the X and Y axes and an SG90 servo operating the pen-lift mechanism.

![Final 2D CNC pen plotter](media/final.png)

## Working demonstration

The video below shows the final version in operation.

[**▶ Watch the working demonstration (MP4)**](media/caa6c925-1473-479d-9d05-a67c0c4efa45.mp4)

## How it works

I prepare a design in Benbox by importing an image or creating the drawing/text directly in the application. The Arduino Uno runs the compatible Benbox firmware and communicates with the computer over USB. The CNC Shield and A4988 drivers control the two stepper motors, while the SG90 servo raises and lowers the pen.

The machine is intended for pen plotting on paper, so I use the software's **Servo** mode for the pen-lift mechanism rather than operating it as a laser engraver.

## Development journey

### 1. First prototype — Class 7

I made a small working prototype to test the basic idea of moving a pen in two dimensions. For this version, I reused the small motors from an old hard-disk drive. This was my first experiment with building a computer-controlled drawing mechanism.

![First 2D CNC plotter prototype](media/first_prototype.jpeg)

### 2. Improved plotter — Class 10

I later built a larger version using two NEMA 17 stepper motors, one for each axis. I made the structure using MDF board commonly used in furniture. For each axis, I used a threaded rod with nuts to create the linear drive and placed a smooth rod parallel to it to guide the sliding assembly.

I used an SG90 servo to control the pen holder, allowing the pen to lift when the mechanism needs to move without drawing and lower when it needs to draw.

## Hardware used

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino Uno (ATmega328P) | 1 | Main controller |
| CNC Shield V3 | 1 | Interface for the stepper drivers |
| A4988 stepper-driver modules | 2 | Drive the X- and Y-axis motors |
| NEMA 17 stepper motors | 2 | Move the two axes |
| SG90 servo motor | 1 | Raise and lower the pen |
| MDF board | — | Frame and structural parts |
| Threaded rods and nuts | 2 axis drives | Convert motor rotation into linear movement |
| Smooth rods | 2 axis guides | Guide the moving assemblies |
| 12 V, 2.5 A DC adapter | 1 | Power source used |
| Pen/sketching instrument | 1 | Drawing tool |

For the wiring overview and mechanical notes, see [Hardware and Construction](docs/hardware.md).

## Software workflow

I used **Benbox Laser Engraver v3.7.99** to prepare and run drawings. It lets me import images, draw directly in the workspace, add text, select the Arduino's serial port, and configure the job. I selected Servo mode for the pen-lift mechanism.

I uploaded the firmware through Benbox's **Update Firmware** dialog. The controller profile shown in my setup was:

```text
UNO(328p)/Benbox Laser 123567/Makeblock Orion
```

The COM port depends on the computer; the screenshots from my setup show COM7. See the [Benbox setup and operation guide](software/README.md) for the workflow and the settings visible in my screenshots. For installation instructions, see the [Benbox installation guide](software/Benbox/README.md).

## Power

I powered the final build using a **12 V, 2.5 A DC adapter**. I also considered a LiPo battery as an alternative, but I have not documented a verified battery specification or protection/regulation arrangement. A battery should not be treated as a drop-in replacement until its voltage range, current capability, connector, and the power requirements of the actual circuit have been checked.

## Repository guide

- [Hardware and mechanical construction](docs/hardware.md)
- [Benbox software setup and operation](software/README.md)
- [Benbox installation guide](software/Benbox/README.md)
- [Firmware notes and upload procedure](firmware/README.md)

## Details I still need to document

Some implementation details were not recorded during the original build. I would rather leave these open than publish guessed values:

- Exact NEMA 17 model and rated current.
- A4988 current-limit and microstepping settings.
- Verified wiring/pin map for the assembled machine.
- Threaded-rod pitch, rod dimensions, and usable drawing area.
- Pen-up and pen-down servo angles.
- Steps-per-millimetre and other calibration values.
- The exact firmware file and its source/version.

## Author

**Arshjeet Singh**  
B.Tech, Information Technology  
Dr. B. R. Ambedkar National Institute of Technology, Jalandhar

[GitHub profile](https://github.com/sys-arshjeetsingh)

## License

No license has been added yet. Until I choose and add one, reuse and redistribution permissions are not granted by this repository.
