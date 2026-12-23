# Hardware and Mechanical Construction

This page documents the components and construction choices I used for the final 2D CNC pen plotter. I have separated confirmed build details from values that I did not record.

## 1. Controller and electronics

| Component | Quantity | Role in my build |
|---|---:|---|
| Arduino Uno (ATmega328P) | 1 | Main controller |
| CNC Shield V3 | 1 | Holds/interfaces the stepper-driver modules |
| A4988 stepper-driver modules | 2 | Drive the X- and Y-axis motors |
| NEMA 17 stepper motors | 2 | Provide motion along the two axes |
| SG90 servo motor | 1 | Controls pen lift and lowering |
| 12 V, 2.5 A DC adapter | 1 | Power source I used |

I used one NEMA 17 motor for the X-axis and one for the Y-axis. The Arduino Uno was fitted with the CNC Shield V3 and two A4988 driver modules.

## 2. Mechanical construction

I made the frame using MDF board of the type commonly used in household furniture.

For each axis, I used:
- One threaded rod with nuts to drive the moving assembly.
- One smooth rod placed parallel to the threaded rod to guide the sliding assembly.

I reused these rods from scrap material. The pen is held in a pen holder, and the SG90 servo operates the pen-lift mechanism.

### Earlier prototype

Before making the NEMA 17 version, I built a smaller working prototype using small motors salvaged from an old hard-disk drive. That prototype helped me test the basic two-dimensional movement concept. The final version uses NEMA 17 stepper motors instead.

## 3. Wiring overview

The wiring reference I used shows the general arrangement for connecting the X- and Y-axis stepper motors, servo, and optional limit switches to a CNC Shield. The actual pin assignments and connections on my assembled machine still need to be recorded from the physical build.

**Important:** Do not use a generic CNC Shield diagram as a substitute for checking the wiring of the actual machine. I have not documented the exact motor coil pairs, servo signal pin, driver current settings, or microstepping jumper positions.

Before treating this project as a build-from-scratch guide, I still need to verify and add:

- X- and Y-axis step/direction wiring.
- Motor coil pairs and connector orientation.
- SG90 signal, power, and ground connections.
- CNC Shield power input polarity.
- A4988 orientation and current-limit adjustment.
- Microstepping jumper configuration.
- Whether limit switches were fitted and connected.

## 4. Power supply

I operated the final build using a **12 V, 2.5 A DC adapter**.

I had also considered using a LiPo battery, but I have not confirmed the battery's cell count, voltage range, discharge rating, connector, or protection/regulation requirements. I would verify the electrical requirements of the complete circuit before using a battery; a battery should not be selected based only on a nominal voltage description.

## 5. Mechanical and calibration values not yet recorded

I did not retain reliable measurements for the following, so I have left them unspecified:

- Threaded-rod diameter and pitch.
- Smooth-rod diameter and length.
- Frame dimensions and usable X/Y travel.
- Steps per millimetre for each axis.
- Pen-up and pen-down servo angles.
- NEMA 17 motor model and rated current.
- A4988 current-limit and microstepping settings.

These values should be measured or recovered from the original working setup before anyone attempts to reproduce the machine.
