# 2D CNC Pen Plotter

An Arduino Uno-based 2D pen plotter developed in two stages: an early prototype using motors salvaged from a hard-disk drive (HDD), followed by an improved build using NEMA 17 stepper motors. The final machine uses a CNC Shield V3 with A4988 stepper-driver modules and an SG90 servo to raise and lower a pen.

> **Project history:** The initial proof-of-concept was built in Class 7. The improved NEMA 17 version was developed in Class 10. This repository documents the build based on the available project information; details that still need measurement or source files are marked as pending rather than guessed.

## Project photographs

Add your original photographs to `media/` and update these paths:

| Development stage | Photograph |
|---|---|
| Early HDD-motor prototype | `media/prototype.jpg` |
| Final NEMA 17 plotter | `media/final-build.jpg` |
| Working demonstration | Add a video link below |

## What it does

The machine moves a pen in two dimensions to reproduce designs on paper. Benbox is used to import images or create drawings/text, configure the job, connect to the Arduino over a serial port, and run the plotter. The SG90 servo is used as the pen-lift actuator when the software is configured for servo operation.

## Development stages

### 1. Initial prototype — Class 7

The first prototype explored the basic idea of computer-controlled pen movement. It used small motors salvaged from an HDD. This prototype became the starting point for the later, more capable machine.

### 2. Improved build — Class 10

The later build replaced the small HDD motors with two NEMA 17 stepper motors, one for each motion axis. The frame was made from MDF board. Each axis uses a threaded rod and nut for drive, alongside a parallel smooth rod to guide the sliding assembly.

## Hardware

| Part | Quantity | Role |
|---|---:|---|
| Arduino Uno (ATmega328P) | 1 | Main controller |
| CNC Shield V3 | 1 | Stepper-driver/controller interface |
| A4988 driver modules | 2 | Drive the X- and Y-axis stepper motors |
| NEMA 17 stepper motors | 2 | X- and Y-axis motion |
| SG90 servo motor | 1 | Pen lift/lower mechanism |
| MDF board | — | Machine frame and structural parts |
| Threaded rods and nuts | 2 axis drives | Convert motor rotation into linear movement |
| Smooth rods | 2 axis guides | Guide the sliding assemblies |
| DC adapter, 12 V / 2.5 A | 1 | Reported power source |
| Pen or sketching instrument | 1 | Drawing tool held in the pen holder |

The exact motor winding/current ratings, A4988 current-limit settings, microstepping configuration, pin assignments, rod dimensions, and usable drawing area have not yet been measured/documented. See [hardware details](docs/hardware.md).

### Power note

The build was operated from a 12 V, 2.5 A DC adapter. A battery alternative was mentioned during development, but its chemistry, cell count, voltage range, current capability, protection, and connector compatibility have not been verified here. Do not substitute a LiPo pack solely on the basis of a nominal voltage description; verify the complete electrical requirements and safe charging/protection arrangement first.

## Software and firmware

- **Benbox Laser Engraver v3.7.99:** Used to import images, draw shapes, add text, configure the job, select a serial port, and run the plotter.
- **Benbox firmware updater:** Used to select the connected Arduino/COM port and the `UNO(328p)/Benbox Laser 123567/Makeblock Orion` controller profile, then choose and upload the firmware file.
- **Arduino IDE:** Available in the development workflow, but the final machine firmware was uploaded through Benbox according to the project notes. No custom Arduino sketch is currently included in this repository.

The Benbox interface provides Laser and Servo operation modes. The pen-lift setup uses Servo mode. The exact firmware HEX file used by the build has not yet been added to this repository. See [firmware notes](firmware/README.md) and [software notes](software/README.md).

## Repository contents

```text
.
├── README.md
├── docs/
│   └── hardware.md
├── firmware/
│   └── README.md
├── software/
│   └── README.md
└── media/
    └── .gitkeep
```

## Demonstration

**Working video:** Add a link to the original demonstration video here once it is uploaded to a shareable video host or added to the repository.

## Reproducing the build

This repository is currently a project record, not yet a complete build guide. Before attempting a rebuild, obtain the original firmware file, confirm the wiring and driver settings, measure the mechanical dimensions, and document the exact Benbox configuration. Do not connect or power the machine based only on generic CNC Shield diagrams: verify the wiring of the actual assembled machine.

1. Assemble the MDF frame and the two axis mechanisms.
2. Verify that each threaded rod drives its axis and each smooth rod guides the slider without binding.
3. Install the Arduino Uno, CNC Shield V3, two A4988 modules, two NEMA 17 motors, and SG90 servo.
4. Verify all wiring, motor coil pairs, power polarity, driver current limits, and servo signal/power connections.
5. Connect the Arduino to the computer and identify its serial/COM port.
6. In Benbox, select the matching controller profile and load the correct firmware file. The original firmware binary is not yet included here.
7. Configure the software for Servo operation, check pen-up/pen-down behaviour, and test movement with the pen clear of the paper.
8. Run a small test drawing and adjust the machine settings carefully.

## Known information still to be documented

- Exact firmware HEX file and its provenance/version.
- Actual wiring/pin map for the assembled machine.
- NEMA 17 motor model and rated current.
- A4988 current-limit and microstepping settings.
- SG90 signal pin and pen-up/pen-down angles.
- Threaded-rod and smooth-rod dimensions/pitch.
- Maximum usable drawing area and calibration values.
- Exact Benbox job settings used for successful drawings.
- Working video URL and original build photographs.

## Author

**Arshjeet Singh**  
B.Tech, Information Technology  
Dr. B. R. Ambedkar National Institute of Technology, Jalandhar

GitHub: https://github.com/sys-arshjeetsingh

## License

No license has been selected yet. Until a license is added, do not assume that the repository grants permission to reuse, modify, or redistribute its contents.
