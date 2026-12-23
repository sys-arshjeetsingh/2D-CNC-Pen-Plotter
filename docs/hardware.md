# Hardware and Mechanical Construction

This page describes the main components and mechanical arrangement of my final 2D CNC pen plotter.

## 1. Controller and electronics

| Component | Quantity | Role in my build |
|---|---:|---|
| Arduino Uno (ATmega328P) | 1 | Main controller |
| CNC Shield V3 | 1 | Interface for the stepper-driver modules |
| A4988 stepper-driver modules | 2 | Drive the X- and Y-axis motors |
| NEMA 17 stepper motors | 2 | Move the two axes |
| SG90 servo motor | 1 | Raise and lower the pen |
| 12 V, 2.5 A DC adapter | 1 | Power source used |

I used one NEMA 17 motor for each axis. The Arduino Uno was fitted with the CNC Shield V3 and two A4988 driver modules.

## 2. Mechanical construction

I made the frame using MDF board commonly used in furniture.

For each axis, I used a threaded rod with nuts to drive the moving assembly and a smooth rod placed parallel to it to guide the assembly. I reused these rods from scrap material.

The pen is held in a pen holder. An SG90 servo operates the pen-lift mechanism, raising the pen when it needs to move without drawing and lowering it for drawing.

## 3. Earlier prototype

Before making the NEMA 17 version, I built a smaller working prototype using small motors salvaged from an old hard-disk drive. That prototype helped me test the basic two-dimensional movement concept. The final version uses NEMA 17 stepper motors instead.

## 4. Power

I powered the final build using a **12 V, 2.5 A DC adapter**.

