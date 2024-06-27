To implement the control system for the Peanut Butter Vector Display (PBVD) using an Arduino, the Arduino sketch needs to handle the following tasks:

Initialize Hardware Components:

Set up the stepper motors and their corresponding drivers.
Configure the laser module control.
Receive and Parse Coordinate Data:

Accept input data, which can be sent via serial communication ~~or read from an SD card~~ (not yet. This and video signal input would be nice to have in the future.) 
Parse the data into coordinates and commands for the stepper motors and laser module.
The controller architecture remains small and simple for use on a mcu platform such as Arduino; a separate utility to feed bitmaps, SVGs or MPEG frames into the PBVD controller driver serially is provided with this project.
Control the Stepper Motors:

Move the stepper motors to the specified coordinates based on the parsed vector data.
Implement smooth motion control and ensure precise positioning.
Activate the Laser Module:

Turn the laser on or off based on the vector data commands.
Control the laser's activation to draw the desired patterns on the peanut butter.

## Vector drawing

A simple drive is provided in the code directory that can be used as a framework to develop further. 
Explanation of the Sketch:
Hardware Initialization:

AccelStepper library is used to control the stepper motors with acceleration and deceleration.
Pins for the stepper motors (X_STEP_PIN, X_DIR_PIN, Y_STEP_PIN, Y_DIR_PIN) and the laser control (LASER_PIN) are defined.
Serial Communication:

The serialEvent function captures incoming serial data into a buffer (inputString). Once a newline character ('\n') is detected, the buffer is flagged as complete.
Data Parsing:

The parseData function extracts coordinates and laser state from the received string. The format is assumed to be X[coord]Y[coord]L[state].
The steppers are moved to the specified coordinates, and the laser is turned on or off based on the command.
Stepper Control:

The steppers are moved to the target position using the moveTo function. The run function is called in a loop to execute the movement smoothly.

## Raster Drawing

### Refresh and Retrace Rate Analysis
The effective refresh and retrace rate of the Peanut Butter Vector Display (PBVD) is influenced by the mechanical limitations of the stepper motors, the luminescent properties of the peanut butter substrate, and the distance between the laser and the display surface.

### Laser Dot Traversal Speed
The stepper motors, operating at an average speed of 33.333 rpm (approximately 3.49 rad/s), enable the laser to pivot around its axes, resulting in the laser dot traversing the display surface. The linear speed 
𝑣
v of the laser dot is a function of the angular velocity 
𝜔
ω and the distance 
𝑑
d from the laser to the display surface, given by 
𝑣
=
𝜔
⋅
𝑑
v=ω⋅d.

For instance, when the laser is positioned 12 inches (0.3048 meters) from the display surface, the linear speed of the laser dot is approximately 1.064 meters per second. Conversely, when the laser is positioned 7 inches (0.1778 meters) from the display surface, the linear speed reduces to approximately 0.621 meters per second. In application, the laser was positioned much further from the display panel (1 meter or greater.)

This relationship illustrates that increasing the distance between the laser and the display surface results in a faster traversal speed of the laser dot, without increasing the load on the stepper motors, as the photons travel at the speed of light and their traversal is effectively instantaneous.

### Refresh Time and Luminescence
For a prototype display surface of 25 cm x 17.5 cm, configured with a low-resolution grid of 50x35 points, the total refresh time can be estimated. The laser activation time per point is approximately 10 milliseconds, accumulating to roughly 17.5 seconds for a complete refresh cycle across 1750 points.

The visible luminescence duration, resulting from the combined phosphorescent and delayed luminescence characteristics of the peanut butter, ranges from 0.5 seconds to 2 seconds post-excitation. Despite the relatively modest refresh rates compared to modern LED or CRT displays, the PBVD benefits significantly from the human eye's persistence of vision. This physiological phenomenon allows the human brain to blend sequential images into a single, continuous visual experience. As a result, the transient luminescence of the peanut butter, combined with the rapid scanning motion of the laser, can produce a coherent and seemingly persistent display image.