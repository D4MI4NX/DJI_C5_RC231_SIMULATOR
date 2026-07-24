# DJI C5 RC231 Simulator Adapter

Use a DJI C5 RC231 remote controller as a virtual Xbox 360 gamepad on Windows.

The flight sticks are fully usable in X and Y directions and simulate gamepad stick inputs.

All 4 DJI press buttons are simulated as "X,Y,A,B" gamepad buttons and DJI camera scroll wheel simulated as Left/Right Thumb buttons:
<img width="778" height="563" alt="image" src="https://github.com/user-attachments/assets/03a780b5-187d-4fe0-a85d-1add3d0197c3" />

Press 1-4: Simulated X,Y,A,B

Scoll 5: Left Scroll = Simulated Left Thumb Button, Right Scroll = Simulated Right Thumb Button

## Requirements

- Windows 10 or Windows 11.
- Resporitory from [lyunusl](https://github.com/lyunusl), see here: [DJI_RC-N1_SIMULATOR_FLY_DCL](https://github.com/lyunusl/DJI_RC-N1_SIMULATOR_FLY_DCL)
- My "main.py"

## Quick Start

1. Download my "main.py".
2. Install DJI Assistant 2 for Consumer Drones if the controller serial ports do not appear.
3. Download [DJI_RC-N1_SIMULATOR_FLY_DCL](https://github.com/lyunusl/DJI_RC-N1_SIMULATOR_FLY_DCL/tree/master)
4. Swap his "main.py" with my "main.py"
5. Connect the RC-N1 through the bottom USB-C port.
6. Run `run.bat`.
7. Start your game of choice

## Notes

- If you want to swap button placement, open the "main.py" search for "XUSB_BUTTON" and swap it to your need.

## Acknowledgements

The original DJI RC-N1 simulator "main.py" belongs to [lyunusl](https://github.com/lyunusl):

https://github.com/lyunusl/DJI_RC-N1_SIMULATOR_FLY_DCL

This file is an improved version of that work. It adds a simplified config to use all buttons on the controller.

The project remains distributed under the Apache License 2.0.

## Tested With

- DJI CS5 / RC231 style controller.
- Real Drone Simulator
- Ukraine Fight Drone Simulator
