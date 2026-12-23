# Hardware and Mechanical Construction

This document records the hardware details confirmed by the builder. Unknown electrical and dimensional values are intentionally left unspecified.

## Controller and motion electronics

| Component | Quantity | Confirmed role |
|---|---:|---|
| Arduino Uno (ATmega328P) | 1 | Main controller |
| CNC Shield V3 | 1 | Hosts/interfaces the stepper-driver modules |
| A4988 stepper-driver modules | 2 | Drive the two stepper motors |
| NEMA 17 stepper motors | 2 | One motor for each axis |
| SG90 servo | 1 | Raises and lowers the pen |
| 12 V, 2.5 A DC adapter | 1 | Reported machine power source |

The builder's Benbox firmware selection screen shows the controller option `UNO(328p)/Benbox Laser 123567/Makeblock Orion`. This records the selected software profile; it does not by itself establish the exact firmware source or board wiring.

## Mechanical construction

- **Frame:** MDF board of the type commonly used in furniture.
- **Axis drive:** One threaded rod with nuts for each axis.
- **Axis guidance:** One smooth rod arranged parallel to the threaded rod for each axis.
- **Pen mechanism:** A pen/sketching instrument is held in a pen holder; the SG90 servo actuates pen lift/lower.

The exact coupler type, bearing/bushing arrangement, rod diameter, thread pitch, axis travel, and frame dimensions are not yet documented.

## Power

The reported supply is a 12 V, 2.5 A DC adapter.

A LiPo battery was mentioned as a possible alternative, but no cell count, voltage range, discharge rating, protection arrangement, or connector details have been confirmed. Do not treat an unspecified LiPo battery as a drop-in replacement. Verify the supply requirements of the actual board, drivers, motors, and servo, including suitable regulation and protection, before changing the power source.

## Wiring and configuration — pending verification

Do not infer pin numbers from a generic CNC Shield V3 diagram. The actual pin map must be transcribed from the assembled machine or its original working configuration.

Record these before publishing a build-ready wiring guide:

- X-axis step/direction connections and motor coil pairs.
- Y-axis step/direction connections and motor coil pairs.
- SG90 signal pin and its power/ground arrangement.
- CNC Shield power input polarity.
- A4988 orientation, current-limit adjustment, and microstepping jumpers.
- Whether limit switches are installed and connected.
- Whether Arduino is powered through USB, the shield, or another regulated supply.

## Calibration data — pending

- Steps per millimetre for X and Y.
- Thread pitch and any mechanical conversion ratio.
- Maximum usable X/Y travel.
- Pen-up and pen-down servo angles.
- Benbox speed/step settings used for reliable plotting.
